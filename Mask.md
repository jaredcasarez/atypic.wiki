The mask submodule contains two class:

### **[Masker](https://github.com/jaredcasarez/atypic/wiki/Masker):**

Used to generate and maintain one mask per instance. Mask generation functions can be run several times within the same instance, creating multiple SubMasker components.

### **[SubMasker](https://github.com/jaredcasarez/atypic/wiki/SubMasker):**

Solely functions as a way to access/reference components of a larger mask, generated within a Masker instance.
