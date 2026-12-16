# ERStruct

ERStruct is a MATLAB toolbox for estimating how many leading principal
components capture population structure in genotype data.

[Download the MATLAB toolbox](https://github.com/Bglvly/ERStruct/releases/latest/download/ERStruct.mltbx) ·
[Example files](Example%20data/) ·
[Paper](https://doi.org/10.1111/biom.13691) ·
[Python implementation](https://github.com/ecielyang/ERStruct)

## Install

The toolbox targets MATLAB R2018a or later. The default single-core mode
uses MATLAB alone. Parallel execution requires Parallel Computing Toolbox.

Choose one installation method.

- **Toolbox** — Download `ERStruct.mltbx` from [Releases](https://github.com/Bglvly/ERStruct/releases)
  and open it in MATLAB to install it.
- **Source** — [Clone the repository](#run-the-example), open its root folder
  in MATLAB, and run
  `addpath(fullfile(pwd, 'Source files'))` for the current session.

Run `which ERStruct -all` to check which copy MATLAB will use. If you see
more than one, keep only the intended version on your MATLAB path.

## Run the example

The [two example files](Example%20data/) are stored separately from the toolbox
using Git LFS (about 159 MiB in total). With [Git LFS](https://git-lfs.com/)
installed, run these commands in a terminal.

```sh
git clone https://github.com/Bglvly/ERStruct.git
cd ERStruct
git lfs pull
```

For an existing clone, run just `git lfs pull` from the repository root.
If either `.mat` file is only a few hundred bytes, it is still an LFS pointer.

After installing the toolbox or adding the source folder, set MATLAB's
current folder to the repository root. The following example uses both files
in `Example data/` and returns the estimated number of components in `K_hat`.

```matlab
dataDir = fullfile(pwd, 'Example data');
K_hat = ERStruct(2504, dataDir, ["test_chr21", "test_chr22"], 10000, 1e-4)
```

## Input files

- Use a numeric matrix in each `.mat` file, with individuals in rows and
  markers in columns. Entries can be `0`, `1`, `2`, or `NaN` for missing values.
- Match the matrix name to the file name. For example, `test_chr21.mat`
  must contain a variable named `test_chr21`.
- Use the same individuals in the same row order across all files. The first
  argument must match the number of rows in each matrix.
- Pass the folder separately and omit the `.mat` extension from each file
  name. If memory is limited, split the columns across smaller files.

See [ERStruct.m](Source%20files/ERStruct.m) for the full argument list.

## Citation

If you use ERStruct in your research, please cite the following paper.

Xu, Y., Liu, Z., & Yao, J. (2023). [An eigenvalue ratio approach to inferring
population structure from whole genome sequencing data](https://doi.org/10.1111/biom.13691).
*Biometrics, 79*(2), 891–902.

GitHub's **Cite this repository** menu uses [CITATION.cff](CITATION.cff) to
provide the reference in APA and BibTeX formats.

## Build the toolbox

The [toolbox project](ERStruct.prj) packages the three MATLAB files in
[`Source files/`](Source%20files/). From the repository root, build a separate
copy in MATLAB with the following command.

```matlab
matlab.addons.toolbox.packageToolbox('ERStruct.prj', fullfile(tempdir, 'ERStruct.mltbx'))
```

Maintainers can also run [Build MATLAB toolbox](https://github.com/Bglvly/ERStruct/actions/workflows/package.yml)
manually. It builds the package in MATLAB R2024b, installs it, and checks the
version and installed files against the project before uploading the artifact.
