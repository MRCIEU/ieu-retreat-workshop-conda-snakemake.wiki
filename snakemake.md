# Introduction to Snakemake

This is a *very* brief introduction to the Snakemake pipeline orchestrator

We won't be covering the aspects that are substantially related to data engineering,
and this talk is 

So why specifically would you need a pipeline orchestrator?

## What are the benefits of using snakemake 

### Documentation as code



---

### Various Quality-of-life (QOL) features

Instead of needing you to implement these, snakemake has builtin QOL features

- early detection

- parameters

- logs

- dry-run

- resource constraints

---

## Structure of a snakefile

```
configfile: "config.yml"

rule all:
    "The default rule"
    input:
        fig_summary = "results/fig_summary.png",
        fig_individual = expand("results/fig_{country_code}.png",
                                country_code=config["country_codes"])

for country_code in config["country_codes"]:
    rule:
        name: f"transform_{country_code}"
        params:
            country_code=f"{country_code}"
        input:
            script = "1-transform.R",
            input_data = "data/WHO-COVID-19-global-data.csv"
        output:
            plot_data = f"intermediates/plot_df_{country_code}.csv"
        shell: """
        mkdir -p intermediates results
        Rscript {input.script} {input.input_data} {params.country_code} {output.plot_data}
        """

rule plot_individual:
    "Make a plot for an individual country"
    input:
        script = "2-plot.R",
        input_data = "intermediates/plot_df_{country_code}.csv"
    output:
        output_figure = "results/fig_{country_code}.png"
    shell: """
    Rscript {input.script} {input.input_data} {output.output_figure}
    """

rule plot_summary:
    "Make a summary plot"
    input:
        script = "3-plot-sum.R",
        input_data = [f"intermediates/plot_df_{country_code}.csv" for country_code in config["country_codes"]]
    output:
        output_figure = "results/fig_summary.png"
    shell: """
    Rscript {input.script} {output.output_figure} {input.input_data}
    """

rule dag:
    "Visualise the dag plot of the pipeline"
    output:
        output_figure = "dag.png"
    shell: """
    snakemake --dag | dot -Tpng > {output.output_figure}
    """


rule clean:
    "Clean up"
    shell: """
    if [ -d intermediates ]; then
      rm -r intermediates
    else
      echo directory intermediates does not exist
    fi
    if [ -d results ]; then
      rm -r results
    else
      echo directory results does not exist
    fi
    if [ -f dag.png ]; then
      rm dag.png
    fi
    """
```

---

## Frequently used commands

### List available rules

```
snakemake -l
```

### Execute a rule

```
snakemake --cores 1 <RULE>
# or
snakemake -c 1 <RULE>
```

### Force execute a rule

```
snakemake -c 1 -f <RULE>
```

### Visualize a dag

![dag](https://github.com/user-attachments/assets/a0e64ac7-cda7-4e57-b736-a3c90c699484)

---

## Results

![fig_GB](https://github.com/user-attachments/assets/31816fac-c2d1-47c9-86aa-e7f4c0be80f4)

![fig_summary](https://github.com/user-attachments/assets/7e2099ea-fcbc-4b6e-8545-4cbb3decf3d0)
