> [!NOTE]
> This article is still being worked on and is not finished.


ZenFS is organized into a emulation and backend system. Sometimes referred to as layers, these are the two primary concepts that work together.

### Emulation

The emulation layer converts Node.js API calls into method calls on backends. It handles path translation (including symlinks) and permissions.

### Backends

Backends sit behind the emulation layer and provide base functionality.