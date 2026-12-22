---
aliases:
- sysfs attributes
- device attributes
- kobject guide
tags:
  - linux
  - kernel
  - sysfs
  - kobject
  - device-model
  - c
  - cheatsheet
---

# sysfs: device attributes as files
> exporting driver state through the device model, one value per file

## 1. What sysfs is for

sysfs is the kernel's view of the device model, mounted at `/sys`. Every `device`, `driver`, `bus`, and `class` is a `kobject` in that tree. A driver adds attributes to expose state and configuration:

```
/sys/bus/platform/drivers/mydrv/
/sys/devices/platform/mydrv.0/threshold
/sys/class/leds/...
```

Use sysfs when the data belongs to a **device** and fits the "one value per file" rule. It is not a general-purpose channel:

|Use sysfs for|Use something else for|
|---|---|
|device configuration and status|process or global kernel state → [[procfs]]|
|one scalar per file (`threshold`, `enable`)|binary protocols → [[character_devices]]|
|stable ABI consumed by udev/tools|structured messages → [[netlink]]|
|device-model lifetime management|developer-only knobs → debugfs|

sysfs is ABI. Once an attribute is merged and documented under `Documentation/ABI/`, its name, units, and semantics must stay compatible. Adding a new attribute is cheap; changing an existing one is not.

## 2. The object model in one paragraph

A `kobject` is a reference-counted directory entry. A `kset` is a collection of kobjects. A `device` embeds a kobject and adds parent/bus/driver links; a `device_driver` embeds a kobject and a `struct device_driver` with callback tables. `class` groups devices by function (`/sys/class/net`, `/sys/class/tty`). You rarely create raw kobjects; most drivers attach attributes to a `device` and let the driver core manage the directory.

The important consequence: the lifetime of an attribute is tied to the object that owns it. `dev_groups` on a driver are created and removed automatically with the device; `device_create_file()` is a manual registration you must undo yourself.

## 3. Device attributes

The standard pattern is a pair of callbacks and a macro:

```c
#include <linux/device.h>
#include <linux/sysfs.h>

struct mydev {
	unsigned int threshold;
	bool         enabled;
	bool         has_feature;
};

static ssize_t threshold_show (struct device *dev,
			       struct device_attribute *attr, char *buf)
{
	struct mydev *d = dev_get_drvdata ( dev );

	return sysfs_emit ( buf, "%u\n", d->threshold );
}

static ssize_t threshold_store (struct device *dev,
				struct device_attribute *attr,
				const char *buf, size_t count)
{
	struct mydev *d = dev_get_drvdata ( dev );
	unsigned int value;
	int ret;

	ret = kstrtouint ( buf, 0, &value );
	if ( ret )
		return ret;
	if ( value > 100 )
		return -EINVAL;

	d->threshold = value;
	return count;
}

static DEVICE_ATTR_RW ( threshold );
```

- `DEVICE_ATTR_RW(name)` defines `dev_attr_name` with `.show` and `.store`; `DEVICE_ATTR_RO` and `DEVICE_ATTR_WO` define one-directional attributes.
- `show` returns the number of bytes written to `buf`; `store` returns `count` on success or a negative errno.
- `sysfs_emit()` knows the PAGE_SIZE buffer and is preferred over `sprintf`/`scnprintf`. `sysfs_emit_at()` writes at an offset for multi-part output.
- Parse with `kstrtouint()`, `kstrtoint()`, `kstrtobool()`, `kstrtoul()`, not `sscanf`. `sysfs_streq()` compares strings including the trailing newline.
- Userspace sees the file as text: `cat threshold`, `echo 42 > threshold`.

## 4. Groups: attach attributes to a driver

A single attribute is rarely enough. Group them and hand the group to the driver core:

```c
static ssize_t enabled_show (struct device *dev,
			     struct device_attribute *attr, char *buf)
{
	struct mydev *d = dev_get_drvdata ( dev );

	return sysfs_emit ( buf, "%d\n", d->enabled );
}

static ssize_t enabled_store (struct device *dev,
			      struct device_attribute *attr,
			      const char *buf, size_t count)
{
	struct mydev *d = dev_get_drvdata ( dev );
	bool value;
	int ret;

	ret = kstrtobool ( buf, &value );
	if ( ret )
		return ret;

	d->enabled = value;
	return count;
}

static DEVICE_ATTR_RW ( enabled );

static struct attribute *mydev_attrs[] = {
	&dev_attr_threshold.attr,
	&dev_attr_enabled.attr,
	NULL,
};
ATTRIBUTE_GROUPS ( mydev );
```

`ATTRIBUTE_GROUPS(mydev)` expands to `mydev_groups[]`, which is what the driver declares:

```c
static int my_probe (struct platform_device *pdev)
{
	struct mydev *d;

	d = devm_kzalloc ( &pdev->dev, sizeof ( *d ), GFP_KERNEL );
	if ( !d )
		return -ENOMEM;

	d->threshold = 50;
	platform_set_drvdata ( pdev, d );
	return 0;
}

static struct platform_driver my_driver = {
	.probe = my_probe,
	.driver = {
		.name      = "mydrv",
		.dev_groups = mydev_groups,
	},
};
module_platform_driver ( my_driver );
```

The driver core creates the files when the device binds and removes them when it unbinds — no manual cleanup, no dangling attributes after `rmmod`.

For conditional attributes, supply a custom `struct attribute_group` with `.is_visible`:

```c
static umode_t mydev_attr_visible (struct kobject *kobj,
				   struct attribute *attr, int n)
{
	struct mydev *d = dev_get_drvdata ( kobj_to_dev ( kobj ) );

	return d->has_feature ? attr->mode : 0;
}
```

Returning `0` hides the attribute. The same hook is useful for read-only vs read-write variants of the same value.

## 5. Raw kobjects and manual attributes

When there is no device to attach to, create a kobject under `/sys/kernel`:

```c
static struct kobject *mymod_kobj;
static unsigned int value;

static ssize_t value_show (struct kobject *kobj,
			   struct kobj_attribute *attr, char *buf)
{
	return sysfs_emit ( buf, "%u\n", value );
}

static ssize_t value_store (struct kobject *kobj,
			    struct kobj_attribute *attr,
			    const char *buf, size_t count)
{
	unsigned int v;
	int ret;

	ret = kstrtouint ( buf, 0, &v );
	if ( ret )
		return ret;

	value = v;
	return count;
}

static struct kobj_attribute value_attr =
	__ATTR ( value, 0644, value_show, value_store );

/* init */
mymod_kobj = kobject_create_and_add ( "mymod", kernel_kobj );
if ( !mymod_kobj )
	return -ENOMEM;
if ( sysfs_create_file ( mymod_kobj, &value_attr.attr ) ) {
	kobject_put ( mymod_kobj );
	return -ENOMEM;
}

/* exit */
sysfs_remove_file ( mymod_kobj, &value_attr.attr );
kobject_put ( mymod_kobj );
```

This is the manual path: you own creation, removal, and the kobject reference. Prefer a device/class when one exists, because the driver core then handles all of it.

## 6. Rules that keep sysfs usable

- **One value per file.** Do not require userspace to parse `"threshold=42,enabled=1"`; expose two files.
- **Text only.** Numbers in decimal (or `0x` with base 0), booleans as `0`/`1` or `Y`/`N` via `kstrtobool`. Binary blobs go to `bin_attribute` or debugfs, not to a normal attribute.
- **Newline-terminated output.** Tools expect it; `sysfs_emit()` with `"%u\n"` is the convention.
- **Permissions are part of the interface.** `0444` for read-only status, `0644` for root-writable configuration. Avoid `0666`.
- **Document the ABI.** Add an entry under `Documentation/ABI/` when the attribute is for userspace, not just for debugging.
- **Notifications are explicit.** If userspace polls an attribute, call `sysfs_notify(kobj, NULL, "name")` when the value changes; sysfs does not poll on its own.
- **No sleeping under locks in `store`.** The callback runs in process context, but it may be called with the device lock held by the caller; keep critical sections short and use the driver's own mutex for state.

## 7. Pitfalls

- **`sprintf` into `buf`** — the buffer is PAGE_SIZE; a long value overflows. `sysfs_emit()` is bounded and returns the length.
- **Returning `0` from `store`** — userspace sees a zero-byte write and may retry forever. Return `count` after applying the value.
- **Returning `count` from `show`** — the file reports more bytes than it wrote, and userspace reads garbage. Return the `sysfs_emit()` result.
- **`device_create_file()` without `device_remove_file()`** — the attribute outlives the state it points to. Use `dev_groups` unless you have a reason not to.
- **Freeing driver state before removing the group** — `rmmod` or unbind can still call `show`/`store`. Remove attributes first, then free.
- **Attribute name collisions** — two attributes with the same name in one directory make `sysfs_create_group()` fail; check the return value.
- **`is_visible` returning a mode for a hidden attribute** — return `0`, not the attribute's mode, when the feature is absent.
- **Using sysfs for large or structured data** — you will end up parsing a text protocol in the kernel; use ioctl, netlink, or debugfs instead.
- **Forgetting `kobject_put()`** — the directory leaks and the module cannot be unloaded cleanly.

## Related

- [[kernel_modules]] — module lifecycle and registration
- [[drivers]] — platform drivers and the device model behind these attributes
- [[procfs]] — global text state and `seq_file`
- [[character_devices]] — file-descriptor interfaces for binary protocols
- [[netlink]] — structured kernel/userspace messaging
- [[kernel_synchronization]] — protecting state behind attributes
- [[debugging_kernel]] — debugfs and dynamic debug
- [[uapi]] — UAPI headers, sysfs ABI documentation and stable interface rules
