# linear-code

An interactive command-line simulator of **binary linear error-correcting codes** sent over a **binary symmetric channel**, written in Rust.

You pick a code (its length `n`, dimension `k` and generator matrix) and a channel error probability `p_e`. The program then encodes data, sends it through the noisy channel, decodes it and shows how many errors were corrected. You can do this with a single vector, with text, with an image, or as a statistical test over many random vectors.

## How it works

- **Code.** The generator matrix is in standard form, `G = [ Iₖ | A ]`. You give only the parity part `A` (a `k × (n − k)` matrix), or let the program generate a random one. The parity-check matrix is derived from it as `H = [ Aᵀ | Iₙ₋ₖ ]`. In general this is `[ −Aᵀ | Iₙ₋ₖ ]`, but over GF(2) the minus sign does nothing.
- **Channel.** A memoryless binary symmetric channel: each bit is flipped independently with probability `p_e`.
- **Encoding.** A message `m` of length `k` becomes the codeword `c = m · G` of length `n`.
- **Decoding.** Step-by-step syndrome decoding (Vanstone & van Oorschot, *An Introduction to Error Correcting Codes with Applications*, 1989, p. 79). Coset leader weights for every syndrome are precomputed once. The decoder then walks over the positions of the received word and flips a bit whenever this lowers the weight of the syndrome's coset leader, stopping when the syndrome is zero. Since `G` is in standard form, the message is the first `k` symbols of the corrected word.
- **Byte data.** Text and images are split into bits and grouped into vectors of length `k`. The last vector is padded with zeros if needed, and the padding is removed after decoding. Vectors are processed in parallel with [rayon](https://crates.io/crates/rayon).

## Requirements

- Rust with support for the 2024 edition (Rust 1.85 or newer) and Cargo.

## Building

```sh
git clone https://github.com/Aidas21J/linear-code.git
cd linear-code
cargo build --release
```

## Usage

```sh
cargo run --release -- [mode]
```

| Mode | What it does |
|------|--------------|
| `vector` (default) | Encode, send and decode one vector you type in, with the errors shown step by step |
| `text` | Send text typed in the console or read from a file, both without and with coding |
| `image` | Send an image's RGB pixels, both without and with coding, and save both results |
| `analysis` | Send many random vectors with coding and report the error rate |

### Setup (all modes)

On start-up the program asks for:

1. **`n`**, the code length.
2. **`k`**, the code dimension (`1 ≤ k ≤ n`).
3. **Custom generator parity?** (`y/N`). Answer `y` to enter the `k × (n − k)` parity part one element at a time (each `0` or `1`). The identity part is added automatically. Answer `n` (or press Enter) for a random parity part.
4. **`p_e`**, the channel error probability, between `0` and `1`. Both `0.1` and `0,1` are accepted.

The resulting generator matrix `G` and parity-check matrix `H` are then printed.

After each round you can run another one and change `p_e` without rebuilding the code.

### Vector mode

Enter a message of `k` bits as a string with no spaces, for example `1011`. The program shows:

- the encoded codeword,
- what was received, with `^` under each bit the channel flipped (you can also replace the received vector with your own to test specific error patterns),
- the decoded message, with `^` under each bit that still differs from the original,
- the number of errors from the channel and in the final vector.

### Text mode

Choose whether to read from a file (`y`) or type one line in the console (`n`). The text is sent twice, once without coding and once with it, and the bit error count of each is printed.

For file input (the file must be valid UTF-8), the results are written to the **current working directory** as:

- `<name>-without-coding.txt`
- `<name>-with-coding.txt`

Corrupted bytes that are not valid UTF-8 are shown with replacement characters in console mode.

### Image mode

Enter the path to an image in any format the [`image`](https://crates.io/crates/image) crate can read (PNG, JPEG, BMP, …). It is converted to 8-bit RGB, and the raw pixel bytes are sent without and with coding. The results are saved to the **current working directory** using the original extension:

- `<name>-without-code.<ext>`
- `<name>-with-code.<ext>`

Lossless formats such as PNG are recommended, so that saving the image does not add compression artefacts of its own.

### Analysis mode

Enter how many random `k`-bit vectors to send. Each one is encoded, sent and decoded, and the program prints the total number of bit errors and the error proportion, `bit errors / (vectors × k)`.

## Output streams

Prompts and progress messages go to **stderr**, and results (encoded and decoded vectors, error counts) go to **stdout**. The progress messages include how long each step took, in microseconds.

## Limitations

- Only binary codes (GF(2)) are implemented, although the algebra and code traits are written generically over finite fields.
- Building the coset leader table goes through all `2ⁿ` words of length `n`, and the table holds `2ⁿ⁻ᵏ` entries. Start-up time and memory therefore grow exponentially with `n`, so keep `n` fairly small (around 20 or lower is fast).
- Output files keep only the input's file name, so they are always written to the directory the program is run from.

## Project structure

```text
src/
├── main.rs                      # picks the mode from the command-line argument
└── app/
    ├── app.rs                   # App: interactive setup of the code and channel
    ├── base_app.rs              # BaseApp trait, log_activity! timing macro
    ├── buffer_app.rs            # sending byte buffers with or without coding (parallel)
    ├── single_vector_app.rs     # vector mode
    ├── text_app.rs              # text mode
    ├── image_app.rs             # image mode
    ├── analysis_app.rs          # analysis mode
    ├── ui.rs                    # console input helpers
    ├── core/
    │   ├── linear_code.rs       # generic LinearCode trait: encoding and decoding
    │   ├── binary_linear_code.rs
    │   ├── memoryless_channel.rs
    │   ├── symmetric_channel.rs
    │   ├── vec_codec.rs         # bytes <-> vectors trait
    │   └── universal_vec_codec.rs
    └── algebra/                 # finite fields (GF(2)), dynamic vectors and matrices
```

## Dependencies

- [`image`](https://crates.io/crates/image) for reading and writing images
- [`rand`](https://crates.io/crates/rand) for random generator matrices, channel noise and test vectors
- [`rayon`](https://crates.io/crates/rayon) for processing vectors in parallel
