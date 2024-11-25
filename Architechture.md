> [!NOTE]
> This article is still being worked on and is not finished.


ZenFS is organized into a emulation, backend, `FileSystem` system. Sometimes referred to as layers, these are the primary concepts that work together.

### Emulation

The emulation layer converts Node.js API calls into method calls on backends. It handles path translation (including symlinks) and permissions.

### Backends

Backends sits behind the emulation layer and handles configuration of a `FileSystem`. A backend is just an object that implements `Backend`, and creates a new `FileSystem` instance.

### `FileSystem`

`FileSystem` provides the base functionality of backends. Put simply, `FileSystem` is an abstraction of any arbitrary storage medium.