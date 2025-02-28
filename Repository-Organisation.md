[Back to Contents](Home).

The source code [repository](https://github.com/ILLGrenoble/takin) is organised as follows:

- The [Takin core](https://github.com/ILLGrenoble/takin/core) repository contains the central *Takin* modules, which are licensed under the [GNU GPL version 2](https://github.com/ILLGrenoble/takin/blob/master/LICENSE). They are written in C++14. These modules comprise, for example,
  - the [real and reciprocal space visualisation](https://github.com/ILLGrenoble/takin/tree/master/core/tools/taz),
  - the [resolution calculator](https://github.com/ILLGrenoble/takin/tree/master/core/tools/res), [convolution simulator](https://github.com/ILLGrenoble/takin/tree/master/core/tools/monteconvo) and [fitter](https://github.com/ILLGrenoble/takin/tree/master/core/tools/convofit),
  - the [scan viewer](https://github.com/ILLGrenoble/takin/tree/master/core/tools/scanviewer),
  - etc.

- The separate [Magpie](https://github.com/ILLGrenoble/magpie) project repository contains the *Takin* modules having to do with linear spin-wave calculations and (mostly) magnetic and polarised scattering. They are licensed under the [GNU GPL version 3](https://github.com/ILLGrenoble/magpie/blob/master/LICENSE). Some other, non-magnetic modules also reside here because they use the same license and codebase as the magnetic ones. They are written in C++20. The modules in this group comprise, for example,
  - the [magnon calculator](https://github.com/ILLGrenoble/magpie/tree/master/tools/magdyn),
  - the [magnetic](https://github.com/ILLGrenoble/magpie/tree/master/tools/magstructfact) and [nuclear](https://github.com/ILLGrenoble/magpie/tree/master/tools/structfact) structure factor calculators,
  - the [CIF file loader](https://github.com/ILLGrenoble/magpie/tree/master/tools/cif2xml),
  - the [Brillouin zone calculator](https://github.com/ILLGrenoble/magpie/tree/master/tools/bz),
  - the [scan browser](https://github.com/ILLGrenoble/magpie/tree/master/tools/scanbrowser) for treating polarised scan data,
  - etc.

- The [tlibs](https://github.com/ILLGrenoble/takin/tree/master/tlibs) directory contains the physical-mathematical template library *tlibs* version 1 that is used by the core module. *Tlibs* is licensed under either the [GNU GPL version 2](https://github.com/ILLGrenoble/takin/blob/master/tlibs/COPYING.GPLv2) or the [GNU GPL version 3](https://github.com/ILLGrenoble/takin/blob/master/tlibs/COPYING.GPLv3). Its code is written in C++11 / C++14.

- The [tlibs2](https://github.com/ILLGrenoble/magpie/tree/master/tlibs2) directory contains the physical-mathematical template library *tlibs* version 2 that is used by the *Magpie* module. *Tlibs 2* is licensed under the [GNU GPL version 3](https://github.com/ILLGrenoble/magpie/blob/master/tlibs2/LICENSE). Its code is written in C++20.

- The [data](https://github.com/ILLGrenoble/takin/tree/master/data) directory contains example data files and tutorials for *Takin*.

- The [setup](https://github.com/ILLGrenoble/takin/tree/master/setup) directory contains scripts to build and install *Takin*.

- The [magnon-plugin](https://github.com/ILLGrenoble/takin/tree/master/magnon-plugin) directory contains the magnetic dynamics plugin module for the [resolution convolution simulator/fitter](Resolution-Convolution). It is described [here](Magnon-S(Q,-E)-Model).


Further modules can be found in the [internal repository group](https://code.ill.fr/scientific-software/takin/):
- The [mnsi](https://code.ill.fr/scientific-software/takin/plugins/mnsi) repository contains the helimagnon and skyrmion dynamics plugin module for the [resolution convolution simulator](Resolution-Convolution) that was used in [our skyrmion paper](http://dx.doi.org/10.1126/science.abe4441).

- The [paths](https://code.ill.fr/scientific-software/takin/paths) repository contains the triple-axis pathfinder, which is described in more detail [here](https://github.com/ILLGrenoble/taspaths/wiki).
