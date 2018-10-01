# BUILDING

`  mkdir build && cd build`
  - makes a directory called build and enters it

`  cmake -DUNIX_STRUCTURE=0 -DCMAKE_INSTALL_PREFIX="${HOME}/obs-studio-portable" ..`
  - sets the environment variables to install in a specific directory, namely ~/obs-studio-portable

`  make -j4 && make install`
  - run 4 make jobs in parallel and make install once they complete

  this is the Linux system agnostic build guide, other distributions have
  more complicated processes but this is universal

  finally, go to ~/obs-studio-portable/bin/64bit/ and run ./obs

# TESTING

