

my GPU chip <http://vulkan.gpuinfo.org/displayreport.php?id=1027>

### Mesa >= 17.0
<https://pkg-xorg.alioth.debian.org/howto/build-mesa.html>



> cd && mkdir mesa && cd mesa

> git clone https://anongit.freedesktop.org/git/mesa/mesa.git

Check latest version in <https://cgit.freedesktop.org/mesa/mesa/> . For Vulkan necessary at least 17.0.0.

Dependecies for build
> sudo apt-get install flex python-mako
>./configure

if error 

```

```
remove from configure
```
LT_INIT(disable-static)
LT_PREREQ(2.2)
```

# LunarG
I didn't have problems with official doc
<https://vulkan.lunarg.com/doc/sdk/latest/linux/getting_started.html>