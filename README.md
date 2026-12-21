# rattle-demo

16 short [Rattle](https://github.com/anthropics/rattle) lessons. Start with a greeting and build up to a ticket office that can prove it sells the right number of seats.

**[Start with hello world](lessons/01_hello.rt)** · [Run a lesson](#run-a-lesson) · [See all 16](#lessons)

## Can you spot the bug?

Eight seats are available. You sell three, then someone asks for six. The second order is too big, so five seats are still free. This function gets that example right. Where does it go wrong?

```rust
fn book(left: u8, wanted: u8) -> u8
    ensures sold { wanted ≤ left → result + wanted ≡ left }
    ensures refused { left < wanted → result ≡ left }
{
    if wanted < left {
        left - wanted
    } else {
        left
    }
}
```

A `u8` holds a whole number from 0 to 255. Read the first `ensures` as “if the order fits, the remaining seats plus the order must equal the starting count.” The second says a refused order leaves the count alone.

<details>
<summary>See the counterexample Rattle found</summary>

One seat left. One seat requested. The check `1 < 1` is false, so the function returns 1. The first promise now says `1 + 1 ≡ 1`.

Change `<` to `<=` in the `if`. Both versions return 5 for the original two orders. Only the corrected version keeps the promise for every pair of inputs.

See [the working program](lessons/16_box_office.rt) and [its proof](proofs/16_box_office.antt).

</details>

## Run a lesson

On an Apple silicon Mac with Python 3.10 or newer, open Terminal and run

```sh
git clone https://github.com/alexvresearch/rattle-demo.git
cd rattle-demo
./setup-mac
./run 01
```

You get `hello, rattle!`. Open [01_hello.rt](lessons/01_hello.rt), replace `"rattle"` with your name and run it again. Every lesson ends with a change to try.

[Setup](setup-mac) downloads the [community Mac port v0.1.4](https://github.com/xymoxy/rattle/releases/tag/v0.1.4-arm64-macos) and its matching sources, checks both SHA-256 hashes and keeps them in `.rattle/`. If you already built that port, set `RATTLE_HOME` to its repo root and skip setup.

Lessons 01–11 compile and run without proof checking. For 12–16, `./run` checks the [AnTT](https://github.com/anthropics/rattle/tree/main/antt) proofs before running the program. These lessons return a byte instead of printing, so the runner displays it for you.

```sh
./run 13       # proof checked, result: 7
./run 16       # proof checked, result: 5
./run --check  # compare all 16 with the expected outputs in the files
```

The [official toolchain](https://github.com/anthropics/rattle/tree/main/rattle) targets x86-64 Linux. This runner uses the [unofficial Mac port](https://github.com/xymoxy/rattle/tree/v0.1.4-arm64-macos/rattle/bootstrap/macos#what-is-proved-and-what-is-tested). Its proofs cover the program's intermediate representation. The final step to ARM64 machine code is outside that proof.

## Lessons

| Open a lesson | What to try |
| --- | --- |
| [01 · Hello world](lessons/01_hello.rt) | Put a variable inside a greeting. |
| [02 · Variables](lessons/02_variables.rt) | Remove `mut` and see which line fails. |
| [03 · Functions](lessons/03_functions.rt) | Price 22 tickets without overflowing a byte. |
| [04 · Branches](lessons/04_branches.rt) | Give the last seat its own sign. |
| [05 · Loops](lessons/05_loops.rt) | Count the free seats in a row. |
| [06 · Ownership](lessons/06_ownership.rt) | Try admitting the same guest twice. |
| [07 · Borrowing](lessons/07_borrowing.rt) | Read and edit one string without copying it. |
| [08 · Structs](lessons/08_structs.rt) | Call a method on the same ticket twice. |
| [09 · Enums](lessons/09_enums.rt) | Handle both kinds of pass with `match`. |
| [10 · Option](lessons/10_option.rt) | Pop a seat from an empty vector. |
| [11 · Result](lessons/11_result.rt) | Explain why an order was refused. |
| [12 · Postconditions](lessons/12_postconditions.rt) | Break a promise about the return value. [Proof](proofs/12_postconditions.antt) |
| [13 · Preconditions](lessons/13_preconditions.rt) | Try selling a seat from an empty row. [Proof](proofs/13_preconditions.antt) |
| [14 · Mutation](lessons/14_mutation.rt) | Compare a borrowed value before and after a sale. [Proof](proofs/14_mutation.antt) |
| [15 · Composition](lessons/15_composition.rt) | Use the first sale's guarantee to justify the next. [Proof](proofs/15_composition.antt) |
| [16 · Box office](lessons/16_box_office.rt) | Recreate the one seat bug above. [Proof](proofs/16_box_office.antt) |

## How to read a proof

Open [lesson 13](lessons/13_preconditions.rt) beside [its proof](proofs/13_preconditions.antt).

```rust
fn sell_one(left: u8) -> u8
    requires { 0 < left }
    ensures { result + 1 ≡ left }
{
    left - 1
}
```

1. The caller owes `requires`. In `sell_one(8)` that means showing `0 < 8`.
2. Inside the function, `known.requires` gives us that fact. Subtracting one is safe.
3. The function owes `ensures`. The proof uses `grind_qf` to check the arithmetic. The caller can now work out that the answer is 7 using the promise alone.

Change `sell_one(8)` to `sell_one(0)` and run `./run 13`. Look for `sell_one-requires` in the error. It tells you the caller broke the rule. Restore the 8 before running `./run --check`.

For more, see the [Rattle guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) and [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md).
