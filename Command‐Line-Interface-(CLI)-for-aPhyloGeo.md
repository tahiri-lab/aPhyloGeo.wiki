The aPhyloGeo tool now includes a command-line interface (CLI) built with Typer, allowing users to run pipelines and process genetic and climatic trees directly from the terminal. This feature enhances usability and facilitates integration into automated workflows.

### Usage

To see the available commands and options, you can run:

```bash
python aphylogeo/main.py --help
```

### Main Command Structure

```bash
python aphylogeo/main.py [OPTIONS] COMMAND [ARGS]...
```

### Description

A tool for processing climatic and genetic data to generate phylogenetic trees.

### Global Options

| Option                     | Description                                                             |
|----------------------------|-------------------------------------------------------------------------|
| `--install-completion`     | Install completion for the current shell.                               |
| `--show-completion`        | Show completion for the current shell, to copy it or customize the installation. |
| `--help`                   | Show help message and exit.                                            |

### Commands

#### 1. Climate Pipeline

This command runs the climatic pipeline that processes climatic trees.

```bash
python aphylogeo/main.py climate-pipeline [OPTIONS]
```

**Options:**

| Option           | Type   | Description                                                             |
|------------------|--------|-------------------------------------------------------------------------|
| `--file-name`    | `TEXT`   | The name of the file containing the climatic data. [default: ./datasets/example/geo.csv] |
| `--output`       | `TEXT`   | The name of the file to save the climatic trees. [default: ./datasets/example/climaticTrees.nwk] |
| `--help`         |        | Show help message and exit.                                            |

**Example Usage:**

```bash
python aphylogeo/main.py climate-pipeline --file-name './datasets/example/geo.csv' --output './datasets/example/climaticTrees.nwk'
```

#### 2. Genetic Pipeline

This command runs the genetic pipeline that processes genetic trees.

```bash
python aphylogeo/main.py genetic-pipeline [OPTIONS]
```

**Options:**

| Option                     | Type   | Description                                                             |
|----------------------------|--------|-------------------------------------------------------------------------|
| `--reference-gene-filepath`| `TEXT`   | The path to the reference gene file. [default: ./datasets/example/sequences.fasta] |
| `--output`                 | `TEXT`   | The name of the file to save the genetic trees. [default: ./datasets/example/geneticTrees.json] |
| `--help`                   |        | Show help message and exit.                                            |

**Example Usage:**

```bash
python aphylogeo/main.py genetic-pipeline --reference-gene-filepath './datasets/example/sequences.fasta' --output './datasets/example/geneticTrees.json'
```

#### 3. Run Command

The `run` command executes both pipelines, processes the trees, and performs phylogeographic analyses.

```bash
python aphylogeo/main.py run [OPTIONS]
```

**Options:**

| Option            | Type   | Description                                                             |
|-------------------|--------|-------------------------------------------------------------------------|
| `--climatic-tree` | `TEXT`   | The name of the file containing the climatic trees. [default: None]    |
| `--genetic-tree`  | `TEXT`   | The name of the file containing the genetic trees. [default: None]     |
| `--output`        | `TEXT`   | The name of the file to save output results. [default: ./results/output.json] |
| `--help`          |        | Show help message and exit.                                            |

**Example Usage:**

To run phylogenetic analysis with pre-generated climatic and genetic trees:

```bash
python aphylogeo/main.py run --climatic-tree './datasets/example/climaticTrees.nwk' --genetic-tree './datasets/example/geneticTrees.json' --output './result.csv'
```

**Screenshot:**

![image](https://github.com/user-attachments/assets/f414a773-7a7b-42c9-bee5-d2e75e78ed3a)

To run phylogenetic analysis with only pre-generated genetic trees:

```bash
python aphylogeo/main.py run --genetic-tree './datasets/example/geneticTrees.json' --output './result.csv'
```

![image](https://github.com/user-attachments/assets/2fd64f8b-f32e-4be3-ab89-99f1186a85e4)


### Complete Example Workflow

To run both pipelines in sequence, you can execute:

1. Generate Climatic Trees:

    ```bash
    python aphylogeo/main.py run climate-pipeline --file-name './datasets/example/geo.csv' --output './datasets/example/climaticTrees.nwk'
    ```

2. Generate Genetic Trees:

    ```bash
    python aphylogeo/main.py genetic-pipeline --reference-gene-filepath './datasets/example/sequences.fasta' --output './datasets/example/geneticTrees.json'
    ```

3. Process Both Trees:

    ```bash
    python aphylogeo/main.py run --climatic-tree './datasets/example/climaticTrees.nwk' --genetic-tree './datasets/example/geneticTrees.json' --output './result.csv'
    ```