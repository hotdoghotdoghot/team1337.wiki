# BUILDING

`  mkdir build && cd build`
  - makes a directory called build and enters it

`  cmake -DUNIX_STRUCTURE=0 -DCMAKE_INSTALL_PREFIX="${HOME}/obs-studio-portable" ..`
  - sets the environment variables to build in a specific directory, namely ~/obs-studio-portable

`  make -j4 && make install`
  - run 4 make jobs in paralell and make install once that completes

  this is the liunx system agnostic build guide, other distibutions have
  more complicated systems but this should be universal

  finally, go to ~/obs-studio-portable/bin/64bit/ and run ./obs

# TESTING