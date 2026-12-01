# Integrated Test

Integrated test can be marked by `#[test(test_name)]` attribute.
The marked block will be identified as test, and executed through `veryl test` command.

There are three ways to describe integrated test:

* Native test
* SystemVerilog test
* [cocotb](https://www.cocotb.org) test

Native test uses Veryl's built-in simulator, while SystemVerilog test and cocotb test use an external RTL simulator.
About external RTL simulators used by `veryl test`, see [Simulator](../06_development_environment/07_simulator.md).
For all test types, if `--wave` option is specified, waveforms are generated.

Tests can be skipped by adding `#[ignore]` attribute.
Ignored tests are not executed by default, but can be run with `--ignored` option.
`--include-ignored` option runs both normal and ignored tests.

Test-only code paths can be enabled by combining the [`#[ifdef]`/`#[ifndef]`](./06_declaration/08_attribute.md) attribute with names defined for the test.
Names can be defined through the `[test].defines` field of `Veryl.toml`, or by the `--define NAME` (`-D NAME`) option of `veryl test`.
The two sources are merged, and for SystemVerilog and cocotb tests, the same names are also passed to the external simulator.

```veryl,playground
#[test(test_ignored)]
#[ignore]
module test_ignored {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    initial {
        rst.assert();
        $finish();
    }
}
```

## Native test

Native test allows writing testbenches directly in Veryl without embedding SystemVerilog or using external frameworks.
A module with `#[test(test_name)]` attribute (without `embed` declaration) is treated as a native test.

The following testbench components are available:

* `$tb::clock_gen` — clock signal generator (with optional `#(period: N)` parameter)
* `$tb::reset_gen` — reset signal generator (with optional `#(cycles: N)` parameter)
* `$tb::file` — file handle for writing output files
* `$tb::random` — random-number generator (with the value type as a generic argument)
* `$tb::queue` — queue (with the element type and the capacity as generic arguments)
* `$tb::runtime_args` — runtime arguments given to `veryl test`

In addition to the built-in components, verification components written in Rust can be used through the `$comp` namespace.
See [Using a Component](./13_integrated_test/01_using_a_component.md).

And the following system functions can be used in `initial` blocks:

* `$assert(condition)`, `$assert(condition, format, args...)` — check an assertion during simulation. On failure the simulation stops immediately and the test is reported as failed. `format` is a format string in the same style as `$display`, and `args` provides values formatted into it.
* `$assert_continue(condition)`, `$assert_continue(condition, format, args...)` — same as `$assert` but the simulation continues after a failure, so multiple failures can be collected in a single run. The test is still reported as failed.
* `$finish()` — terminate simulation

### Basic example

```veryl,playground
module Counter (
    clk: input  clock    ,
    rst: input  reset    ,
    cnt: output logic<32>,
) {
    always_ff {
        if_reset {
            cnt = 0;
        } else {
            cnt += 1;
        }
    }
}

#[test(test_counter)]
module test_counter {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    var cnt: logic<32>;

    inst dut: Counter (
        clk: clk,
        rst: rst,
        cnt: cnt,
    );

    initial {
        rst.assert();
        clk.next(10);
        $assert(cnt == 32'd10);
        $finish();
    }
}
```

### Testbench methods

`clock_gen` provides the `next` and `start` methods to advance clock cycles:

* `clk.next()` — advance clock by 1 cycle
* `clk.next(N)` — advance clock by `N` cycles
* `clk.start()` — keep the clock running until the test ends (see [Running the clock until the test ends](#running-the-clock-until-the-test-ends))
* `clk.start(N)` — the same as `clk.start()`, but fail the test if the clock takes more than `N` cycles

`reset_gen` provides the `assert` method to assert reset:

* `rst.assert()` — assert reset synchronized to clock
* `rst.assert(duration)` — assert reset for specified duration

The reset duration can also be configured at instantiation:

```veryl,playground
#[test(test_reset_cycles_param)]
module test_reset_cycles_param {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen #( cycles: 5 ) ( clk );

    // ...

    initial {
        rst.assert();
        // ...
    }
}
```

### Multiple initial blocks

A test module can have multiple `initial` blocks.
Each block runs as an independent process, like `initial` blocks in SystemVerilog:
while one block waits at `clk.next()`, the other blocks continue.
All blocks waiting for the same clock are resumed at the same edge, and blocks resumed at the same time run in declaration order.
The `initial` blocks inside the instantiated modules also run as their own processes.

```veryl,playground
#[test(test_multi_initial)]
module test_multi_initial {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    var done: logic;

    initial {
        done = 0;
        rst.assert();
        clk.next(5);
        done = 1;
    }

    initial {
        clk.next(8);
        $assert(done == 1);
        $finish();
    }
}
```

### Running the clock until the test ends

`clk.next(N)` fixes the number of cycles up front.
When the end of a test is decided by something else, such as a [component](./13_integrated_test/01_using_a_component.md) that checks the results, `clk.start()` keeps the clock running instead.
`clk.start()` returns at once, and the clock keeps running even after all `initial` blocks have ended.
The test ends at the first of:

* `$finish()`
* a component's `finish` request
* a failure (`$assert`, a component's `fail`)

```veryl,playground
#[test(test_component_driven)]
module test_component_driven {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    var req: logic;
    var ack: logic;

    inst dut: Peripheral ( clk, rst, req, ack );

    // Requests `finish` once all the checks have passed
    inst chk: $comp::my_checker ( clk, req, ack );

    initial {
        clk.start();
        rst.assert();
        req = 1;
    }
}
```

After `clk.start()`, `clk.next(N)` waits for `N` edges of the running clock, from the block that started it or from another one.
Calling `clk.start()` on a running clock does nothing.

A test with nothing to end it runs forever.
`clk.start(N)` takes a limit as a safety net: the test fails if the clock takes more than `N` cycles after `clk.start(N)`.
A test that ends within `N` cycles passes, including one that ends at the `N`-th cycle.

```veryl,playground
#[test(test_cycle_limit)]
module test_cycle_limit {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    // ...

    initial {
        clk.start(100000); // fail if `chk` has not requested `finish` within 100000 cycles
        rst.assert();
        req = 1;
    }
}
```

### Function calls in testbench

Testbench methods like `clk.next` can be called from user-defined functions:

```veryl,playground
#[test(test_function_call)]
module test_function_call {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    var cnt: logic<32>;

    // inst dut: Counter (clk, rst, cnt);

    function step_n (
        n: input logic<32>,
    ) {
        clk.next(n);
    }

    initial {
        rst.assert();
        step_n(5);
        step_n(5);
        $assert(cnt == 32'd10);
        $finish();
    }
}
```

### Hierarchical reference

Signals inside the DUT can be read from an `initial` block through a hierarchical path.
The path starts at an instance of the test module, and goes through nested instances by `.`.
Internal signals don't have to be routed to the top level for observation.

```veryl,playground
module Sub (
    clk: input clock   ,
    rst: input reset   ,
    din: input logic<4>,
) {
    var internal_reg: logic<4>;
    always_ff {
        if_reset {
            internal_reg = 0;
        } else {
            internal_reg = din + 1;
        }
    }
}

module Top (
    clk: input clock   ,
    rst: input reset   ,
    din: input logic<4>,
) {
    inst u_sub: Sub ( clk, rst, din );
}

#[test(test_hier)]
module test_hier {
    inst clk: $tb::clock_gen;
    inst rst: $tb::reset_gen ( clk );

    var din: logic<4>;

    inst dut: Top ( clk, rst, din );

    initial {
        rst.assert();
        din = 4'b0001;
        clk.next();
        $assert(dut.u_sub.internal_reg == 4'h2, "unexpected value");
        $display("internal_reg = %h", dut.u_sub.internal_reg);
        $finish();
    }
}
```

The referenced value can be used like any other expression, such as an argument of `$assert` and `$display`, a condition of `if`, and an operand with bit select.

There are the following restrictions:

* A hierarchical reference is available only in `initial` blocks of a test module.
  Using it in RTL context like `always_comb`, or in a module which is not a test module, is reported as `invisible_identifier`.
* It can't be used in a function because a function body is shared with RTL callers.
* An instance array can't be a part of a hierarchical path.

A hierarchical reference is not counted as a reference to the signal.
So a signal which is read only through a hierarchical reference is reported as `unused_variable`.
It can be suppressed by the [`#[allow(unused_variable)]`](./06_declaration/08_attribute.md) attribute.

A hierarchical reference can also be the destination of `$readmemh`, so a memory inside the DUT can be loaded from a test module.
The destination must be a whole variable; a part of the variable, such as an element select, can't be used.
Because nothing in the DUT assigns the memory, its declaration needs [`#[allow(unassign_variable)]`](./06_declaration/08_attribute.md).

```veryl,playground
module Rom (
    addr: input  logic<2> ,
    data: output logic<32>,
) {
    #[allow(unassign_variable)]
    var mem: logic<32> [4];

    assign data = mem[addr];
}

#[test(test_hier_readmemh)]
module test_hier_readmemh {
    var addr: logic<2> ;
    var data: logic<32>;

    inst dut: Rom ( addr, data );

    initial {
        $readmemh("rom.hex", dut.mem);
        addr = 3;
        $assert(dut.mem[0] == 32'h1);
        $assert(data == 32'h4);
        $finish();
    }
}
```

### File output

`$tb::file` is a file handle for writing output files during a native test.
Unlike `clock_gen` and `reset_gen`, it is declared with `var`, then opened, written, and closed inside an `initial` block:

* `f.open(name)` — open file `name` for writing, truncating any existing content
* `f.append(name)` — open file `name` for writing, appending to any existing content
* `f.write(format, args...)` — write formatted text, using the same format style as `$display`
* `f.flush()` — flush buffered output to disk
* `f.close()` — close the file

```veryl,playground
#[test(test_file)]
module test_file {
    var f: $tb::file;

    initial {
        f.open("out.txt");
        f.write("hex=%h dec=%d\n", 8'hAB, 8'd42);
        f.close();

        f.append("out.txt");
        f.write("appended\n");
        f.flush();
        f.close();

        $finish();
    }
}
```

Like other `$tb::*` components, `$tb::file` can only be used inside a `#[test]` module.

### Random number generation

`$tb::random` is a random-number generator for native tests.
The value type is given as a generic argument at declaration.
It must be a 2-state integer type of at most 64 bits — for example `u8`–`u64`, `i8`–`i64`, `bbool`, or a `bit<N>` with `N` up to 64.
4-state types (`logic` / `lbool`), floating-point types, and widths over 64 bits are rejected.

It is declared with `var`, then used inside an `initial` block:

* `r.seed(value)` — set the seed
* `r.get()` — return a uniform random value over the full range of the element type
* `r.get_range(min, max)` — return a uniform random value in the inclusive range `min..=max`
* `r.get_seed()` — return the current seed

```veryl,playground
#[test(test_random)]
module test_random {
    var r: $tb::random::<u32>;
    var x: u32               ;

    initial {
        r.seed(42);
        x = r.get();
        x = r.get_range(0, 99);
        $finish();
    }
}
```

A specific bit width is used by binding it to a type first (a `bit<N>` cannot be written directly as a generic argument):

```veryl,playground
#[test(test_random_width)]
module test_random_width {
    gen my_t: type                = bit<12>;
    var r   : $tb::random::<my_t>;
    var x   : my_t               ;

    initial {
        x = r.get(); // 12-bit random
        $finish();
    }
}
```

When neither `--seed` nor `[test].seed` is specified, each generator is seeded from a run-wide random base seed, so a run is not reproducible across invocations.
Passing an explicit seed (via `--seed`, `[test].seed`, or `r.seed(...)`) makes the generated sequence reproducible.
Like other `$tb::*` components, `$tb::random` can only be used inside a `#[test]` module.

### Queue

`$tb::queue` is a queue for native tests, e.g. to hold the expected values of a scoreboard.
The element type `T` and the capacity `N` are given as generic arguments: `$tb::queue::<T, N>`.
`T` can be any fixed-width packed type, including 4-state types, types wider than 64 bits, enums, structs/unions and floating-point types.
Unpacked arrays and `string` are rejected.
`N` is optional and defaults to `0`, which means unbounded.

It is declared with `var`, then used inside an `initial` block:

* `q.push_back(value)` / `q.push_front(value)` — add `value` at the back / front; `value` is evaluated in the width of the element type
* `q.pop_front()` / `q.pop_back()` — remove and return the front / back element
* `q.drop_front()` / `q.drop_back()` — remove the front / back element without returning it
* `q.front()` / `q.back()` — return the front / back element without removing it
* `q.clear()` — remove all elements
* `q.size()` — return the number of elements
* `q.is_empty()` — return whether the queue is empty
* `q.is_full()` — return whether the queue is full (always false for an unbounded queue)

A queue is shared by the `initial` blocks of the test module, so one block can push expected values while another pops and checks them:

```veryl,playground
#[test(test_scoreboard)]
module test_scoreboard {
    inst clk: $tb::clock_gen;
    var exp: $tb::queue::<u8, 16>;

    initial {
        for i in 0..4 {
            exp.push_back(i);
            clk.next();
        }
    }

    initial {
        clk.next(8);
        for i in 0..4 {
            $assert(exp.pop_front() == i);
        }
        $finish();
    }
}
```

Reading an empty queue with `pop_*` / `front` / `back` returns X for a 4-state element type and 0 for a 2-state element type, and `drop_*` on an empty queue does nothing.
Pushing to a full queue drops the pushed value.
Neither case is reported as an error.

### Runtime arguments

Runtime arguments let a value be chosen when a test is run rather than when it is written, such as which scenario to run or how many rounds.
They are given to `veryl test` with the `--runtime-arg` option:

```
veryl test --runtime-arg VERBOSE --runtime-arg ROUNDS=4 --runtime-arg TESTNAME=random_test
```

* `NAME` gives a flag, and `NAME=VALUE` gives a value. The text is split at the first `=`, so a value may contain `=`.
* The option can be repeated. When a name is given more than once, the last one wins.
* Every test the command runs receives the same arguments.

`$tb::runtime_args` reads them in a native test.
It is declared with `var`, and its methods can be called only inside `initial` and `final` blocks:

* `args.exists(name)` — return 1 if `name` was given, as a flag or a value, and 0 otherwise
* `args.get_int(name, default)` — return the value of `name` as an integer, or `default` if `name` was not given
* `args.get_string(name, default)` — return the value of `name` as a string, or `default` if `name` was not given

```veryl,playground
#[test(test_runtime_args)]
module test_runtime_args {
    var args     : $tb::runtime_args;
    var rounds   : u32;
    var test_name: string;

    initial {
        rounds    = args.get_int("ROUNDS", 2);
        test_name = args.get_string("TESTNAME", "basic_test");
        if args.exists("VERBOSE") == 1 {
            $display("%s: %0d rounds", test_name, rounds);
        }
        $finish();
    }
}
```

An integer value is written in decimal, or in hexadecimal or binary with a `0x` / `0b` prefix, optionally preceded by `-`, with `_` allowed between digits (`4`, `-3`, `0x1f`, `0xdead_beef`).
Assigned directly to a variable, it takes the width of that variable, a negative value in two's complement; used in any other expression, it is an `i64`.
A value that is not an integer, a value that does not fit, and reading the value of a name given as a flag fail the test.

A `string` variable written only in `initial` / `final` blocks, such as `test_name` above, can hold a text known only when the test runs.
It supports assignment, `if ?:`, `==`, `!=`, printing with `%s`, and passing to a component method or to `$tb::file`'s `open` / `append`.
Selecting part of it, concatenating it, comparing its order, and assigning it to a `string` driven by `always_comb`, `always_ff`, `assign` or `let` are reported as errors by the simulator.

Components read the same arguments themselves; see [Writing a Component](./13_integrated_test/02_writing_a_component.md).
When `veryl test` runs a SystemVerilog simulator, the winning argument of each name is passed as a plusarg (`+NAME` / `+NAME=VALUE`), to be read with `$test$plusargs` / `$value$plusargs`.

## SystemVerilog test

SystemVerilog test can be described with `inline` specifier.
The top level module of the block must have the same name as the test name.

The messages through `$info`, `$warning`, `$error` and `$fatal` system function are handled by Veryl compiler, and shown as exectution log.
The calls of `$error` and `$fatal` are treated as test failure.

The following example, a SystemVerilog source code embedded by `embed` declaration are marked as test.

```veryl,playground
#[test(test1)]
embed (inline) sv{{{
    module test1;
        initial begin
            assert (0) else $error("error");
        end
    endmodule
}}}
```

## cocotb test

cocotb test can be described with `cocotb` specifier.
The target module name for test should be specified by the second argument of `#[test]` attribute.

```veryl,playground
#[test(test1, ModuleA)]
embed (cocotb) py{{{
    # cocotb code
}}}
```
