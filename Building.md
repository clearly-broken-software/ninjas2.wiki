* *Note that Ninjas2 uses **submodules**, a regular `git clone` won't pull in all the sources. Use `git clone --recursive`.*
### Dependencies:
On Debian based distro's:
* libgl1-mesa-dev
* libx11-dev
* libsndfile1-dev
* libsamplerate0-dev

If you want a standalone jack binary install either `libjack-dev` or `libjack-jackd2-dev`.

* *Note that Ninjas2 requires GL >= 3.0 to show the graphical interface.*

### Building
``` 
git clone --recursive https://github.com/rghvdberg/ninjas2.git
cd ninjas2
make
```
### Installing
There is no ~~`make install`~~, binaries will appear in ` ~/ninjas2/bin/`, just copy the binaries to a appropriate location.
* For the **lv2 plugin** copy the whole `ninjas2.lv2` directory to `~/.lv2` or `/usr/lib/lv2`
* The **vst** is a single file, copy `ninjas2-vst.so` to `~/.vst` or `/usr/lib/vst`
