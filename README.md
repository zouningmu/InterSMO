# Inter-SMO Dataset

This dataset provides 1,000 samples for research on source mask optimization (SMO). The target layouts are 32 nm metal layer clips drawn from **MetalSet** in [LithoBench](https://github.com/shelljane/lithobench). Each sample contains a target layout and its corresponding mask, illumination source, and simulated resist image.

## Dataset Overview

| Property | Description |
| --- | --- |
| Number of samples | 1,000 |
| Target layout origin | LithoBench MetalSet |
| Technology node | 32 nm |
| Layer type | Metal |
| Contents per sample | Target, mask, source, and resist |
| Source and mask generation | GD-SMO, a gradient descent method with alternating optimization |
| Generation hardware | 8 NVIDIA A100 GPUs operating in parallel |
| Approximate generation time per sample on one GPU | 1 minute |
| Optical imaging method | Abbe method |
| Exposure wavelength | 193 nm |
| Numerical aperture (NA) | 1.35 |

## Sample Contents

Each sample contains four corresponding components:

- **Target:** The desired layout pattern, taken from LithoBench MetalSet.
- **Mask:** The mask pattern corresponding to the target layout.
- **Source:** The illumination source distribution associated with the mask.
- **Resist:** The simulated resist image produced using the corresponding source and mask.

The source and mask within each sample form a pair. The resist image records the simulated printing result of that pair for comparison with the target layout.

## Data Generation

The source and mask pairs are generated using **GD-SMO**, an SMO method based on gradient descent with alternating optimization. GD-SMO alternately optimizes the source while holding the mask fixed and optimizes the mask while holding the source fixed. The resulting source and mask are then used to generate the corresponding resist image through lithography simulation.

Dataset generation is performed in parallel using **8 NVIDIA A100 GPUs**, with each GPU processing a separate sample. Generating one sample takes approximately **1 minute on a single GPU**. 

## Lithography Simulation

Optical imaging is simulated using the **Abbe method**, with an exposure wavelength of **193 nm** and a numerical aperture of **1.35**. The corresponding source and mask are used together in the lithography simulation to generate the resist image.

## Data Origin and Acknowledgment

The target layout clips originate from **MetalSet**, a subset of LithoBench. We thank the LithoBench authors for making their layout resources available to the research community. This dataset builds on those target layouts by providing the associated source, mask, and resist results for SMO research.

- [LithoBench repository](https://github.com/shelljane/lithobench)
- [LithoBench paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/604b9fa9e1c16284e6517d923cf9ff20-Abstract-Datasets_and_Benchmarks.html)

## License

The original contributions provided by the Inter-SMO dataset authors, including the generated mask, source, and resist annotations, are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent that the authors hold the relevant rights. This license permits sharing and adaptation, including commercial use, provided that appropriate credit is given, a link to the license is included, and any changes are indicated. Please attribute these contributions to the Inter-SMO dataset authors and identify the dataset as **Inter-SMO Dataset**.

The target layouts originate from LithoBench MetalSet and are not relicensed by this notice. They remain subject to their applicable original terms and notices. The [LithoBench repository license](https://github.com/shelljane/lithobench/blob/main/LICENSE) is MIT; retain the applicable upstream copyright and license notices, together with any separate terms accompanying the source data, when redistributing these materials.

The dataset is provided without warranties. See the [CC BY 4.0 legal text](https://creativecommons.org/licenses/by/4.0/legalcode.en) for the full terms governing our contributions. Scientific use should also acknowledge LithoBench as described below.
