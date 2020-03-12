### Documentation ###

All classes and their public & protected members should be documented using Doxygen. The Doxygen documentation is automatically compiled when the CMake-option `SPNC_BUILD_DOC` is enabled. 

### Code formatting ###

The project uses a unified code style. A configuration file for the Clion IDE [is provided here](files/clion-codestyle.xml). 

Each new file should bear the following header:
```
//
// This file is part of the SPNC project.
// Copyright (c) 2020 Embedded Systems and Applications Group, TU Darmstadt. All rights reserved.
//
```

The header can be configured via the code templates of the Clion IDE.

### Branching & Review ###

This project follows the `git-flow` model. New features should be developed on feature-branches prefixed with `feature/`, branching from develop. 

Before a feature is merged into develop, please setup a pull-request and request a code review of another project member.