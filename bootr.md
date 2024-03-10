A comprehensive overview of how to use ``bootr``.

1. Create a ``bootr`` config file. For example:

```lua
local cfg = {}

cfg.initfile = "/rom/programs/clear.lua"
cfg.kernelfile = "/rom/programs/list.lua"
cfg.kernel_mode = 0
cfg.add_args = nil -- ENTIRELY OPTIONAL

return cfg
```

It **MUST** be ``require()``-able by ``bootr``.

2. Supply this as the first argument. Example:

``bootr bootr-cfg``

It then should display the following with the above given config example.

```
Automatically assume init and assorted os files require the kernel when needed, autorun init.
```

If you put ``cfg.kernel_mode`` to ``1``, you can add to ``cfg.add_args``, although that's case-by-case.

For example, if the following file is given:

```lua
local cfg = {}

cfg.initfile = "/rom/programs/clear.lua"
cfg.kernelfile = "/rom/programs/list.lua"
cfg.kernel_mode = 1
cfg.add_args = "debug=1 unbios.support=1 ccpc.support=1"

return cfg
```

It should return:

```
> bootr bootr-cfg.lua
Running the kernel file with the given args.
Running init first though, and assuming init handles setup before kernel.
debug=1 unbios.support=1 ccpc.support=1
```

Before everything gets run.