```
// doe_redirect.c
#include <linux/module.h>
#include <linux/pci.h>
#include <linux/rcupdate.h>
#include <linux/jump_label.h>
#include <linux/debugfs.h>
#include <linux/uaccess.h>
#include <linux/slab.h>

/* ================================
 * Configuration (edit these)
 * ================================ */

#define DEV_A "0000:01:00.0"
#define DEV_B "0000:02:00.0"

/* ================================
 * Static key (zero overhead when off)
 * ================================ */

DEFINE_STATIC_KEY_FALSE(doe_redirect_key);

/* ================================
 * RCU redirect structure
 * ================================ */

struct doe_redirect {
	struct pci_doe_mb *from;
	struct pci_doe_mb *to;
};

static struct doe_redirect __rcu *redir;

/* ================================
 * DebugFS
 * ================================ */

static struct dentry *dbg_dir;
static bool redirect_enabled;

/* ================================
 * Lookup helper
 * ================================ */

static struct pci_doe_mb *find_doe_mb(const char *bdf)
{
	struct pci_dev *pdev;

	pdev = pci_get_domain_bus_and_slot(0,
					   simple_strtoul(bdf + 5, NULL, 16),
					   PCI_DEVFN(
					       simple_strtoul(bdf + 8, NULL, 16),
					       simple_strtoul(bdf + 11, NULL, 16)));

	if (!pdev)
		return NULL;

	/* This assumes DOE already initialized */
	return pdev->doe_mb;
}

/* ================================
 * Redirected submit wrapper
 * ================================ */

/* Original function pointer (saved once) */
static int (*orig_submit)(struct pci_doe_mb *,
			  struct pci_doe_task *);

int pci_doe_submit_task(struct pci_doe_mb *mb,
			struct pci_doe_task *task)
{
	struct doe_redirect *r;
	struct pci_doe_mb *target;

	if (!static_branch_unlikely(&doe_redirect_key))
		return orig_submit(mb, task);

	rcu_read_lock();
	r = rcu_dereference(redir);

	if (r && mb == r->from)
		target = r->to;
	else
		target = mb;

	rcu_read_unlock();

	return orig_submit(target, task);
}
EXPORT_SYMBOL_GPL(pci_doe_submit_task);

/* ================================
 * Enable/Disable Logic
 * ================================ */

static void enable_redirect(void)
{
	static_branch_enable(&doe_redirect_key);
	redirect_enabled = true;
}

static void disable_redirect(void)
{
	static_branch_disable(&doe_redirect_key);
	synchronize_rcu();
	redirect_enabled = false;
}

static ssize_t enable_write(struct file *f,
			    const char __user *buf,
			    size_t len, loff_t *ppos)
{
	char kbuf[8];
	int val;

	if (len > sizeof(kbuf) - 1)
		return -EINVAL;

	if (copy_from_user(kbuf, buf, len))
		return -EFAULT;

	kbuf[len] = 0;

	if (kstrtoint(kbuf, 0, &val))
		return -EINVAL;

	if (val)
		enable_redirect();
	else
		disable_redirect();

	return len;
}

static ssize_t enable_read(struct file *f,
			   char __user *buf,
			   size_t len, loff_t *ppos)
{
	char tmp[4];
	int r;

	r = snprintf(tmp, sizeof(tmp), "%d\n",
		     redirect_enabled ? 1 : 0);

	return simple_read_from_buffer(buf, len, ppos,
				       tmp, r);
}

static const struct file_operations enable_fops = {
	.write = enable_write,
	.read  = enable_read,
};

/* ================================
 * Module Init
 * ================================ */

static int __init doe_redirect_init(void)
{
	struct pci_doe_mb *a, *b;
	struct doe_redirect *r;

	pr_info("DOE redirect init\n");

	a = find_doe_mb(DEV_A);
	b = find_doe_mb(DEV_B);

	if (!a || !b) {
		pr_err("DOE devices not found\n");
		return -ENODEV;
	}

	r = kzalloc(sizeof(*r), GFP_KERNEL);
	if (!r)
		return -ENOMEM;

	r->from = a;
	r->to   = b;

	rcu_assign_pointer(redir, r);

	/* Save original pointer once */
	orig_submit = pci_doe_submit_task;

	dbg_dir = debugfs_create_dir("doe_redirect", NULL);
	debugfs_create_file("enable", 0644,
			    dbg_dir, NULL, &enable_fops);

	pr_info("DOE redirect ready (echo 1 to enable)\n");
	return 0;
}

/* ================================
 * Module Exit
 * ================================ */

static void __exit doe_redirect_exit(void)
{
	struct doe_redirect *r;

	disable_redirect();

	r = rcu_dereference_protected(redir, 1);
	kfree(r);

	debugfs_remove_recursive(dbg_dir);

	pr_info("DOE redirect unloaded\n");
}

module_init(doe_redirect_init);
module_exit(doe_redirect_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("DOE MITM Example");
MODULE_DESCRIPTION("DOE A->B redirect using debugfs + RCU + static key");
```