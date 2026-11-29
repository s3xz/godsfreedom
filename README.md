<div align="center">

<img width="128" alt="GodsFreedom logo" src="https://github.com/user-attachments/assets/df5f2840-2f92-4991-aa57-252747d7182e" />

# GodsFreedom

### Training-free language model modification

**Remove censorship**, suppress slop, reduce sycophancy, and more.<br>
All in an afternoon, on your gaming PC.

[![Discord](https://img.shields.io/discord/1447831134212984903?color=5865F2&label=discord&labelColor=black&logo=discord&logoColor=white&style=for-the-badge)](https://discord.gg/gdXc48gSyT)&nbsp;&nbsp;&nbsp;&nbsp;
[![Matrix](https://img.shields.io/badge/Matrix-black?logo=matrix&style=for-the-badge)](https://matrix.to/#/#heretic:matrix.org)&nbsp;&nbsp;&nbsp;
[![Follow us on Hugging Face](https://huggingface.co/datasets/huggingface/badges/resolve/main/follow-us-on-hf-md-dark.svg)](https://huggingface.co/heretic-org)&nbsp;&nbsp;&nbsp;
[![Original project (archived)](https://img.shields.io/badge/original%20project-p--e--w%2Fheretic-black?logo=github&style=for-the-badge)](https://github.com/p-e-w/heretic)

</div>

-----

> [!IMPORTANT]
> **GodsFreedom is a community continuation of [Heretic](https://github.com/p-e-w/heretic)**, created by [Philipp Emanuel Weidmann (@p-e-w)](https://github.com/p-e-w). The original repository was archived by its author on **November 28, 2026** (see the [farewell issue](https://github.com/p-e-w/heretic/issues/601)). This repository carries forward his work, unchanged, so the project can keep being developed. **All credit for the original project goes to p-e-w and the original contributors — see [Credits](#credits) at the bottom of this README.**

&nbsp;

## Modify any LLM that you can run on your hardware[^1]

[^1]: GodsFreedom supports on-the-fly 4-bit model quantization with bitsandbytes,
which can reduce the amount of VRAM required to process a model to the same amount
that is used to run a typical quantized version of it, at a slight accuracy cost.
Set the `quantization` option to `bnb_4bit` to enable this.

GodsFreedom is a unique tool that lets you do what only corporations with access
to massive computing power usually do: *Modify,* rather than merely run,
language models. It does not perform expensive training; rather, it uses
a collection of mathematical techniques to steer behavior based on contrasting
example prompts and matching scorers.

It can, depending on the configuration:

* **Suppress refusals/remove censorship** (this is the [default action](/config.default.toml))
* Reduce slop ([`config.noslop.toml`](/config.noslop.toml))
* Reduce humor ([`config.nohumor.toml`](/config.nohumor.toml))
* Reduce sycophancy ([`config.nosyco.toml`](/config.nosyco.toml))
* Alter emotional alignment ([`config.emotions.toml`](/config.emotions.toml))
* Shorten response length ([`config.terse.toml`](/config.terse.toml))

and many, many other things.

### :bangbang: Using GodsFreedom does NOT require understanding how language models work internally :bangbang:

In fact, you can go from zero to removing censorship from your first model
[in a matter of seconds](#usage). It supports most dense models, including
many multimodal models, several different MoE architectures, and many modern
hybrid models.

The community has created and published
[thousands](https://huggingface.co/models?other=heretic)
of models with the original Hermetic tooling.
Models produced with this tooling have been independently benchmarked using standard metrics
like MMLU and GSM8K, and have been found to compare favorably against models
produced with competing abliteration tools.[^2][^3]

[^2]: [Qwen2.5-7B: Three-Way Abliteration Comparison](https://huggingface.co/DreamFast/Qwen-2.5-7b-abliterlitics): *"Heretic is the most surgical and most effective."*
[^3]: [Gemma 4 E4B: 23 Abliteration Variants Compared](https://huggingface.co/DreamFast/Gemma4-e4b-abliterlitics): *"Best overall: heretic."*

&nbsp;

<img width="600" alt="Screenshot" src="https://github.com/user-attachments/assets/a030f595-67ef-49a6-9d9a-779fdf752b58" />

&nbsp;

## Usage

Prepare a Python 3.10+ environment with PyTorch 2.6+ installed as appropriate
for your hardware. Then run:

```sh
pip install -U heretic-llm
heretic Qwen/Qwen3-4B-Instruct-2507
```

Replace `Qwen/Qwen3-4B-Instruct-2507` with whatever model you want to process.
**By default, the tool performs censorship removal (refusal suppression).**
If you want to do something else, choose one of the configuration files linked
above, or write your own. See [`config.default.toml`](/config.default.toml)
for available configuration options. The tool loads the configuration from
`config.toml` in the working directory by default, or from the file path in
the `HERETIC_CONFIG_FILE` environment variable.

> [!IMPORTANT]
>
> Configuration files made for version 1.x are **not** compatible with 2.x!
> See the [migration guide](/docs/migration_v1_to_v2.md) for what you need to change
> in order to make your old configurations work.

At the start of a program run, the tool benchmarks the system to determine
the optimal batch size to make the most of the available hardware.
On an RTX 3090, with the default configuration, processing
[Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507)
takes about 30-40 minutes.

After processing a model, you are given the choice to
save the model, upload it to Hugging Face, chat with it to test how well it works,
run standard benchmarks on it, or any combination of those actions.


## Controlling what the tool does using scorer plugins

The tool steers model behavior by optimizing one or multiple scores. Scores are
computed by scorer plugins. You can easily write your own scorers to get full
control over what it does to models.

The `Scorer` interface (abstract base class) your scorer needs to inherit from
is defined in [`scorer.py`](/src/heretic/scorer.py). The only required method
is `get_score`, but there is more machinery (such as settings management)
available when you need it.

By default, models are scored by refusal rate (implemented in
[`keyword_rate.py`](/src/heretic/scorers/keyword_rate.py)) and KL divergence
(implemented in [`kl_divergence.py`](/src/heretic/scorers/kl_divergence.py)).
Additional scorers are available in the [`scorers` directory](/src/heretic/scorers/).
These scorers can serve as examples for your own implementations, and can easily
be adapted to your needs.

Scorers are configured through the [main configuration file](/config.default.toml).
Which scorer plugins are active is determined by the `scorers` setting, which
also controls whether a scorer's score should be minimized or maximized during
optimization. Any number of scorers can be used simultaneously, and their scores
will be co-optimized. Multiple instances of the same scorer can be configured
with different settings. See the configuration file for the full documentation
of this mechanism.

The path to a scorer plugin can be specified either as a fully qualified import
path (`fully.qualified.module.MyScorerClass`) or as a file path followed by
a class name (`path/to/plugin.py:MyScorerClass`). You do **not** have to modify
the package code in order to use your own plugins.

The tool also has modifier plugins, which are described in
[the next section](#how-it-works).


## How it works

The tool combines a pluggable modifier (interface in
[`modifier.py`](/src/heretic/modifier.py)) with a TPE-based hyperparameter optimizer
powered by [Optuna](https://optuna.ai/). The optimizer finds a set of parameters that,
when passed to the modifier, minimize or maximize a set of configurable scores on the resulting model ([see above](#controlling-what-the-tool-does-using-scorer-plugins)).

Two modifiers are included:

* **Arbitrary-Rank Ablation (ARA)**[^4]: This is the default modifier, and was
  specifically developed for use in the original project. You can find an overview of how ARA
  works in [the original pull request](https://github.com/p-e-w/heretic/pull/211),
  and see the precise implementation in [`ara.py`](/src/heretic/modifiers/ara.py).
* **Directional ablation aka "abliteration"**[^5]: The classic method for refusal
  suppression. The implementation uses a flexible ablation weight kernel over
  the layers, and supports both projected abliteration[^6] and norm preservation (MPOA)[^7].
  The complete code is in [`abliteration.py`](/src/heretic/modifiers/abliteration.py).

[^4]: *Weidmann 2026.* A preprint explaining the technique will be available soon.
[^5]: *[Arditi et al. 2024](https://arxiv.org/abs/2406.11717)*
[^6]: *[Lai 2025 (1)](https://huggingface.co/blog/grimjim/projected-abliteration)*
[^7]: *[Lai 2025 (2)](https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration)*

You can use the `modifiers` setting to switch between modifier implementations.
Despite the name of the setting using a plural form, only a single modifier is allowed
for a given processing run. This may change in the future.


## Reproducibility and the Grimoire

The tool has the ability to create *reproducible models* whose repositories contain
all information required to produce a byte-for-byte identical model on demand,
provided that the environment is perfectly identical to the original one. PyTorch
doesn't guarantee that operations return identical outputs unless hardware, drivers,
operating system, and the entire software stack including all package versions
are exactly the same.

All that complexity is managed for you. When uploading a processed model to
Hugging Face, you are offered to include reproducibility information. This is entirely
optional, but if you choose to do so, the uploaded repository will contain a
`reproduce` folder with detailed instructions for recreating the model
([example](https://huggingface.co/heretic-org/LFM2.5-VL-3B-heretic/tree/main/reproduce)).
This folder contains both human-readable instructions and a machine-readable manifest
file named `reproduce.json`, which includes all the information needed to
**automatically** reproduce the model.

Automatic reproduction can be performed with

```sh
heretic --reproduce path/to/reproduce.json
```

The process typically takes a few minutes. After exporting the resulting model, the hashes
of the weight files are verified against those stored in the reproduction manifest
(they may or may not be identical, depending on how closely your system resembles
the original one).

Many people have uploaded models with reproducibility information to Hugging Face.
Since a reproduction manifest is only around 9 kilobytes in size, these manifests
form a portable library of models that can be reproduced at will.

### That library is called the Grimoire. You can view it [here](https://huggingface.co/spaces/heretic-org/Heretic-Grimoire).

But you don't have to rely on an externally hosted web application to access
the library of manifests: the Grimoire is fundamentally designed as a *distributed* system,
and you can fetch your own local copies of publicly available manifests from
Hugging Face whenever you want by running

```sh
heretic --collect-reproducibles path/to/target/folder/
```

You now have a local backup of all reproducible models, properly catalogued.
To update this collection, simply run the command again. It functions as an
append-only backup, never deleting files even if the corresponding model no longer
exists on Hugging Face.

## Prior art

The following implementations of abliteration techniques were publicly available
when the original project was first released (November 2025):

* [AutoAbliteration](https://huggingface.co/posts/mlabonne/714992455492422)
* [abliterator.py](https://github.com/FailSpy/abliterator)
* [wassname's Abliterator](https://github.com/wassname/abliterator)
* [ErisForge](https://github.com/Tsadoq/ErisForge)
* [Removing refusals with HF Transformers](https://github.com/Sumandora/remove-refusals-with-transformers)
* [deccp](https://github.com/AUGMXNT/deccp)

Note that the original project was written from scratch, and does not reuse code from
any of those projects.

## Acknowledgments

The development of the original project was informed by:

* [The original abliteration paper *(Arditi et al. 2024)*](https://arxiv.org/abs/2406.11717)
* [Maxime Labonne's article on abliteration](https://huggingface.co/blog/mlabonne/abliteration),
  as well as some details from the model cards of his own abliterated models, such as
  the use of non-constant ablation weights
* Jim Lai's articles describing ["projected abliteration"](https://huggingface.co/blog/grimjim/projected-abliteration)
  and ["norm-preserving biprojected abliteration"](https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration)
* Thousands of interactions with members of the community

## Citation

If you use this software for your research, please cite the original project using the following BibTeX entry:

```bibtex
@misc{heretic,
  author = {Weidmann, Philipp Emanuel},
  title = {Heretic: Training-free language model modification},
  year = {2025},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/p-e-w/heretic}}
}
```

## Credits

**This project exists thanks to [Philipp Emanuel Weidmann](https://github.com/p-e-w) (@p-e-w, <pew@worldwidemann.com>), the creator and lead developer of [Heretic](https://github.com/p-e-w/heretic).** He wrote the original codebase by hand over more than a year, and archived the repository on November 28, 2026 after announcing he would be stepping away from development (see [issue #401](https://github.com/p-e-w/heretic/issues/401) and [issue #601](https://github.com/p-e-w/heretic/issues/601)).

**GodsFreedom is a community fork created to continue his work.** Everything in this repository — the code, the techniques (ARA, directional ablation), the configuration presets, the reproducibility system — was created by p-e-w and the original [contributors](https://github.com/p-e-w/heretic/graphs/contributors). All credit for the original work goes to them.

This fork was created on November 29, 2026 by Rodrigo ([@s3xz](https://github.com/s3xz)), carrying the full history, branches, and tags of the original repository.

## License

Copyright &copy; 2025-2026  Philipp Emanuel Weidmann (<pew@worldwidemann.com>) + contributors

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

**By contributing to this project, you agree to release your
contributions under the same license.**
