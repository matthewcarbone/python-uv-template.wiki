Welcome to my very opinionated python-uv template! This is basically my workflow condensed down into something simple to start up, so I don't have to constantly remake new repositories in the same style manually. Now, I can just use this boilerplate. I figured I'd also make it available to everyone in case others are interested in how I setup my python projects.

⚠️ This is an opinionated template! It is meant to work with _my_ preferences (sorry!). Please do feel free to modify your own copies accordingly.

# Opinions

I'll list out my aforementioned opinions here.
* `uv` is the best package manager. `conda` is basically dead for pure Python.
* `just` is an incredible command runner and so far the best I've found.
* `pm2` is the best way to run and track _lightweight_ background processes. For heavier workloads I recommend a proper workflow manager like [SLURM](https://slurm.schedmd.com/documentation.html) (for professionally maintained HPC clusters) or [Task Spooler](https://justanhduc.github.io/2021/02/03/Task-Spooler.html) (for single-workstation jobs).
* I use [hatch](https://hatch.pypa.io/latest/) to build the projects and manage versions.
* Jupyter Lab > Jupyter Notebook.
* Jupyter should be served from the `$HOME` directory.

# Dependencies

My workflow requires a few dependencies, which I'll list out here. You'll want to make sure all of this is installed before you use this template.
* [uv](https://docs.astral.sh/uv/) for package management and environments
* [justfile](https://github.com/casey/just/) as a simple command runner
* [pm2](https://pm2.keymetrics.io/) for managing background processes like Jupyter notebooks

Everything else should be handled by uv. You can also probably hack this template to work without much of the above (and some of it only applies to e.g. starting Jupyter notebooks, such as `pm2` to run them in the background) but I would highly recommend you install the above. They're also just excellent programs to learn and have sped up my workflow significantly!

# Quickstart

```bash
just _setup <YOUR_PACKAGE_NAME>
```

That's it!

You can then feel free to delete the first block of code from the `justfile`, and add your own LICENSE file (note that this code itself is released to the public domain via the "unlicense").

Looking at the `justfile`, we can see what the above command actually does:

```just
_setup package_name:
    @echo "Setting up your project for the first time!"
    @echo "You have provided package name {{ package_name }}"
    sed -i '' -e "s/{% package_name %}/test_package_name/" justfile pyproject.toml README.md
    mv package {{ package_name }}
```

All we do is replace a `{% package_name %}` placeholder with your provided package name in the `justfile`, `pyproject.toml` and `README.md` files, as well as rename the default `package_name/` directory to your actual package name.
