# Awesome Finite Element Method (FEM) [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

[![GitHub Pages](https://img.shields.io/github/deployments/tkoyama010/awesome-finite-elements/github-pages?label=github%20pages)](https://tkoyama010.github.io/awesome-finite-elements/)

<h3 align="center">
    <img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/FAE_visualization.jpg" width="30%">
</h3>

> A curated list of awesome stuff related to Finite Element Analysis (FEA) Software for Structural Engineering.
> The [finite element method (FEM)](https://en.wikipedia.org/wiki/Finite_element_method) is a numerical method for solving problems in engineering and mathematical physics.
> Typical problem areas of interest include structural analysis, heat transfer, fluid flow, mass transport, and electromagnetic potential.

This list is a collection of tools, projects, images, and resources conforming to the [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md)

Contributions _very welcome_ but first see [Contributing](CONTRIBUTING.md).

## Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [CAD](#cad)
- [Mesh](#mesh)
- [Others](#others)
- [PDE Solver](#pde-solver)
- [Physics-Informed Neural Networks](#physics-informed-neural-networks)
- [Tutorial](#tutorial)
- [Visualization](#visualization)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## CAD

- [build123d](https://github.com/gumyr/build123d) – A Python CAD modeling library for parametric 3D design, built on OCCT and the CadQuery ecosystem.
- [CadQuery](https://cadquery.readthedocs.io/en/latest/) – A python parametric CAD scripting framework based on OCCT
- [FreeCAD](https://www.freecad.org/) – A free and opensource multiplatform 3D parametric modeler.
- [Shapely](https://github.com/shapely/shapely) – Manipulation and analysis of geometric objects.

## Mesh

- [caexfer](https://github.com/cmccomb/caexfer) – Rust library and CLI for validating and transferring finite-element meshes and results across supported CAE formats
- [Gmsh](https://gitlab.onelab.info/gmsh/gmsh) – A three-dimensional finite element mesh generator with built-in pre- and post-processing facilities.
- [Netgen/NGSolve](https://ngsolve.org/) – Netgen/NGSolve is a high performance multiphysics finite element software. It is widely used to analyze models from solid mechanics, fluid dynamics and electromagnetics. Due to its flexible Python interface new physical equations and solution algorithms can be implemented easily.
- [pyGIMLi](https://github.com/gimli-org/gimli) – Geophysical Inversion and Modeling Library 🌍
- [pygmsh](https://github.com/nschloe/pygmsh) – pygmsh combines the power of Gmsh with the versatility of Python. It provides useful abstractions from Gmsh's own Python interface so you can create complex geometries more easily.
- [scikit-gmsh](https://github.com/pyvista/scikit-gmsh) – A Python package for smoothly connecting PyVista and Gmsh.
- [t8code](https://github.com/DLR-AMR/t8code) – Parallel algorithms and data structures for tree-based AMR with arbitrary element shapes.

## Others

- [DefElement](https://defelement.org/) – an encyclopedia of finite element definitions

## PDE Solver

- [AgentFEM](https://github.com/haoming-luo/agentfem) – Python finite-element workflows built on FEniCSx for structural mechanics, heat transfer, and human–AI collaboration
- [dolfinx](https://github.com/FEniCS/dolfinx) – Next generation FEniCS problem solving environment
- [EduBeam FEM](https://github.com/EduBeamApp/fem) – TypeScript finite element solver for 2D frames and trusses: linear statics and natural frequencies, used by the EduBeam web app
- [FeenoX](https://github.com/seamplex/feenox) – Cloud-first free no-fee no-X uniX-like finite-element(ish) computational engineering tool.
- [FElupe](https://felupe.readthedocs.io/en/latest/) – 🔍 finite element analysis for continuum mechanics of solid bodies
- [Femwell](https://github.com/HelgeGehring/femwell) – FEM mode solver for photonic waveguides
- [GetFEM](https://getfem.org) – Framework for solving systems of coupled nonlinear PDEs.
- [Gridap.jl](https://github.com/gridap/Gridap.jl) – Grid-based approximation of partial differential equations in Julia
- [MFEM](https://mfem.org/) – Lightweight, general, scalable C++ library for finite element methods
- [ppf-contact-solver](https://github.com/st-tech/ppf-contact-solver) – A contact solver for physics-based simulations involving shells, solids and rods.
- [pyelmer](https://github.com/nemocrys/pyelmer) – A python interface to Elmer.
- [PyMAPDL](https://github.com/ansys/pymapdl) – The PyMAPDL project supports Pythonic access to MAPDL.
- [QF Solver](https://github.com/emptiesvoid-cloud/QF_solver) – Open-source Python finite-element solver for structural mechanics and dynamics, with explicit verification and reproducibility evidence ![Python](media/icon/python.png)
- [Ratchet](https://github.com/ratchet-design/ratchet) – Free, open-source local MCP server for mechanical FEA on single parts (STEP in, safety factor, stress pictures and report out); GPL-3.0-or-later
- [SA-FEA](https://www.sa-fea.com/) – Browser-based FEA suite for linear static, nonlinear, and modal analysis, with STEP, IGES, and STL import and automatic tetrahedral meshing; commercial and closed source, with a free account for models below an element limit
- [scikit-fem](https://scikit-fem.readthedocs.io/en/latest/) – Simple finite element assemblers
- [scikit-topt](https://github.com/kevin-tofu/scikit-topt) – Scikit Topology Optimization with SciPy
- [SolveTide](https://github.com/nazeeh111/SolveTide) - CPU finite-element solver for heat and elasticity problems with gradient inspection (MIT).
- [Symfem](https://symfem.readthedocs.io/en/latest/) – A symbolic finite element definition library
- [topopt-rs](https://github.com/cmccomb/topopt-rs) – Rust library for 2D structural topology optimization using finite-element analysis, inspired by Sigmund's 99-line MATLAB code
- [TrussMe](https://github.com/cmccomb/TrussMe) – Python library for linear truss analysis and sizing optimization, including member forces, deflections, mass, and safety factors
- [Xara](https://github.com/peer-open-source/xara) – A batteries-included Python package for fast nonlinear finite element analysis (solid mechanics) ![Python](media/icon/python.png)

## Physics-Informed Neural Networks

- [pinns_for_comp_mech](https://github.com/imcs-compsim/pinns_for_comp_mech) – Implementation of Physics-Informed Neural Networks for Computational Mechanics based on the DeepXDE package.

## Tutorial

- [comet-fenicsx](https://bleyerj.github.io/comet-fenicsx/) – COmputational MEchanics numerical Tours.
- [fenics-sz](https://github.com/cianwilson/fenics-sz) – Jupyter Book and computational repository for modeling subduction zones using FEniCSx.
- [The DOLFINx tutorial](https://github.com/jorgensd/dolfinx-tutorial) – This is the source code for the dolfinx-tutorial webpage.

## Visualization

- [jupyterview](https://github.com/trungleduc/jupyterview) – VTK data visualization extension for JupyterLab
- [PyVista](https://docs.pyvista.org/) – 3D plotting and mesh analysis through a streamlined interface for VTK
- [vedo](https://github.com/marcomusy/vedo) – A python module for scientific analysis of 3D data based on VTK and Numpy
