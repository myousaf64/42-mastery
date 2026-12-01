# 42 mastery

The 42 Abu Dhabi advanced projects, named by the business problem each one
solves. Each project lives in its own repository. Some projects are linked here
as Git submodules.

## Machine learning and data

| Business application | Technical objective | Repo | Status |
|---|---|---|---|
| Cost and demand forecasting | Linear regression by gradient descent, pure standard library | [ft_linear_regression](https://github.com/myousaf64/ft_linear_regression) | Done |
| Risk assessment and classification | One-vs-all logistic regression from scratch, ~98.7% accuracy | [dslr](https://github.com/myousaf64/dslr) | Done |
| Predictive maintenance | Feedforward network with hand-written backpropagation, ~99% accuracy | [multilayer-perceptron](https://github.com/myousaf64/multilayer-perceptron) | Done |
| Automated visual defect detection | Leaf disease image classification | [Leaffliction-V2](https://github.com/myousaf64/Leaffliction-V2) | TODO |
| Resource allocation and scheduling experiments | Q-learning Snake agent, reaches length ~29 | [Learn2Slither](https://github.com/myousaf64/Learn2Slither) | Done |
| Industrial sensor analytics research | EEG brain-computer interface, Common Spatial Patterns from scratch | [total-perspective-vortex](https://github.com/myousaf64/total-perspective-vortex) | Done |
| Custom ML computation library | Linear algebra from scratch, all 14 exercises | [matrix](https://github.com/myousaf64/matrix) | Done |
| Engineering calculations | Polynomial equation solver, degree 2 and below | [computorv1](https://github.com/myousaf64/computorv1) | Done |
| Enterprise calculation engine | Interactive calculator: rationals, complex, matrices, functions | [computorv2](https://github.com/myousaf64/computorv2) | Core done |
| Data processing pipelines | Python for Data Science, module 0: Python basics | [py4DataScience-0-Starting](https://github.com/myousaf64/py4DataScience-0-Starting) | Done |
| Data processing pipelines | Python for Data Science, module 1: NumPy arrays and images | [python-1-array](https://github.com/myousaf64/python-1-array) | TODO |
| Data processing pipelines | Python for Data Science, module 3: object-oriented programming | [python-3-oop](https://github.com/myousaf64/python-3-oop) | TODO |
| Data processing pipelines | Python for Data Science, module 4: data-oriented design | [python-4-dod](https://github.com/myousaf64/python-4-dod) | TODO |
| Business intelligence platform | Data Science Piscine: CSV to dataframe, life-expectancy projection | [datatable](https://github.com/myousaf64/datatable) | TODO |
| Business intelligence platform | Data Science Piscine 0 to 4: PostgreSQL, warehouse, visualization, analysis, ML | [data-science-0](https://github.com/myousaf64/data-science-0) to [4](https://github.com/myousaf64/data-science-4) | TODO |
| Compliance and decision support | Expert System: rule-based reasoning | - | Not on GitHub |
| Supply chain and production planning | Krpsim: resource optimization | - | Not on GitHub |
| Logistics and route optimization | Lem-in: graph algorithms | - | Not on GitHub |
| Quantum computing prototyping | ftl_quantum: qubits, gates, Deutsch-Jozsa, Grover's search | [ftl_quantum](https://github.com/myousaf64/ftl_quantum) | TODO |

## Infrastructure and systems

| Business application | Technical objective | Repo | Status |
|---|---|---|---|
| Enterprise deployment infrastructure | K3s on Vagrant, Traefik Ingress, GitOps with K3d and Argo CD | [Inception-of-Things](https://github.com/myousaf64/Inception-of-Things) | TODO |
| Automated application deployment | Cloud-1: Ansible deploys a containerized web stack to a fresh server | [42cursus-cloud-1](https://github.com/myousaf64/42cursus-cloud-1) | TODO |
| Enterprise network infrastructure lab | BGP at Doors of Autonomous Systems is Simple | - | Not on GitHub |
| Custom OS image builds | Custom Debian-based bootable ISO from scratch | [42debian](https://github.com/myousaf64/42debian) | TODO |
| Embedded Linux platform builds | Linux From Scratch build scripts to a bootable GRUB system | [ft_linux](https://github.com/myousaf64/ft_linux) | TODO |
| Low-level performance engineering | Libc functions rewritten in x86-64 assembly | [libasm](https://github.com/myousaf64/libasm) | TODO |
| Self-replicating code research | Quines in C, x86-64 NASM and Rust | [dr-quine](https://github.com/myousaf64/dr-quine) | TODO |
| Embedded systems command interface | Freestanding shell for TinyOS, C and x86-64, no libc | [tinyShell](https://github.com/myousaf64/tinyShell) | TODO |

## Other

| Project | What it is | Status |
|---|---|---|
| [42_Collaborative_resume](https://github.com/myousaf64/42_Collaborative_resume) | Collaborative resume and interview preparation (private) | Done |

Every project is written without machine learning libraries unless the assignment
allows one.

## Clone

```sh
git clone --recurse-submodules https://github.com/myousaf64/42-mastery.git
```

If you already cloned the repository:

```sh
git submodule update --init --recursive
```

To move every project to the latest commit on its `main` branch:

```sh
git submodule update --remote --merge
```

`42_Collaborative_resume`, is a private repository
and use SSH URLs. Without access, their submodules stay empty. The other repos clone
over HTTPS and need no credentials.
