<img src="assets/logo.png" width="88" height="88" alt="A snowy owl cups its speckled wings around its body.">

# Blyx Conformal

Calibrate a regression interval from held-out errors and measure coverage on a separate test set. Take a fixed regression model’s errors on a calibration set, then attach an interval to each new prediction. The calibration rank uses exact integer arithmetic. Selection works over the input vectors without sorting or allocating a second score array.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-conformal](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-conformal.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-conformal)

## Editor extension

Install **RahulChaube.blyx-conformal** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-conformal-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/conformal#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-conformal-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-conformal-starter-0.1.0.zip)

## Use it in a project

Install [Blyx 0.2.1](https://github.com/Rahulchaube1/blyxxxx/releases/tag/v0.2.1), Rust 1.85 or newer, and a host linker for native compilation. From the directory containing your entry file, pin the library with Git.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-conformal.git vendor/conformal
```

Save this program as `main.blyx` beside `vendor` and run `blyxc native-run main.blyx`.

```blyx
use vendor::conformal::conformal;
fn main() {
    let calibration = cf_calibrate([10, 12, 7, 11], [10, 10, 10, 10], 3, 5);
    let interval = cf_interval(20.0, at(calibration, 0));
    println!(at(calibration, 0));
    println!(at(interval, 0));
    println!(at(interval, 1));
}
```

Expected output:

```text
2
18
22
```

[Run this example in your browser](https://www.blyx-lang.space/play?example=package-conformal)

## API and data contract

| Function | Result |
| --- | --- |
| `cf_calibrate(actual, predicted, numerator, denominator)` | Compute absolute residuals and select [radius, one-based rank, sample count]. |
| `cf_radius(scores, numerator, denominator)` | Select the same result from finite nonnegative scores. |
| `cf_rank(n, numerator, denominator)` | ceil((n+1) × target_coverage), or 0 for an invalid request. |
| `cf_interval(prediction, radius)` | Lower and upper endpoints, inclusive. |
| `cf_coverage(actual, predicted, radius)` | Fraction covered on a separate test set, or −1 for invalid data. |

Pass coverage as a fraction such as 9/10. The denominator is at most 1,000,000 and the numerator must lie strictly between zero and the denominator. The selected radius is an observed score, including when scores tie. An empty calibration result means the request is invalid, numeric limits were exceeded, or the requested coverage requires a rank above the available data. For 90% coverage at least nine calibration rows are necessary to get a finite radius.

Fit the model on separate training data. The standard finite-sample marginal coverage result requires exchangeability between calibration and future examples. Subgroups and time-shifted data can have different coverage. Selection uses constant auxiliary storage and can rescan the scores several times, depending on their range. [Conformal prediction tutorial and assumptions](https://arxiv.org/abs/2107.07511)

## Contribute

Clone this repository, run `blyxc native-run tests.blyx` and `blyxc native-run example.blyx`, and include a failing example with any behavior change. Include the compiler version, inputs and expected output in bug reports. [Open a package issue](https://github.com/Rahulchaube1/blyx-conformal/issues) · [Blyx handbook](https://doc.blyx-lang.space/guide/training-and-monitoring) · [Ecosystem catalog](https://www.blyx-lang.space/packages)

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/conformal/verify_install.blyx
```

On success it prints `conformal: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 14 checks from your own Blyx test program, import `vendor::conformal::verification` and call `conformal_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `conformal_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::conformal::batch` and call `conformal_batch_record(row)` to apply `cf_interval` to one tab-separated record. The columns, in order, are `prediction`, `radius`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/conformal/batch_cli.blyx -- vendor/conformal/batch_sample.tsv` from the extracted Nest package. The first line must match `conformal_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `prediction, radius`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `conformal_bind_columns(header)` once and pass the result to `conformal_bound_record(binding, row)` from `vendor::conformal::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/conformal/batch_cli.blyx -- vendor/conformal/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
