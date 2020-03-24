### Bleeding-edge Testing  

   * [Bleeding-edge testing](https://github.com/ewsdocker/ckaptain/wiki/EdgeTesting#overview)  
      * [Installing CKaptain Edge](https://github.com/ewsdocker/ckaptain/wiki/EdgeTesting#Installing-CKaptain-edge)  

____  
### Overview  
The _bleeding-edge_ development tag _edge_ is the next Docker tag release.  This means that, during its lifetime, the _edge_ source will undergo many modifications before it becomes useful.  

For the _very brave_, and if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named 0.1.2 does not mean that it is no longer bleeding-edge. Don't expect it to work.

#### Installing CKaptain EDGE  

**ckaptain:edge**
<ul>

_edge_ is the Docker tag for the GitHub development version, and future Docker release tag, 0.1.2.

    docker pull ewsdocker/ckaptain:edge
    docker tag ewsdocker/ckaptain:edge ewsdocker/ckaptain:0.1.2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/ckaptain-0.1.2:/root \
               --name=ckaptain-0.1.2 \
           ewsdocker/ckaptain:0.1.2 lms-setup  

optional step (clean up the docker images):

    docker rmi ewsdocker/ckaptain:edge  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/ckaptain:0.1.2  

</ul>  

____  
**ckaptain:edge-gtk3**  
<ul>


_edge-gtk3_ is the Docker tag for the GitHub development version, and future Docker release tag, 0.1.2-gtk3.

    docker pull ewsdocker/ckaptain:edge-gtk3
    docker tag ewsdocker/ckaptain:edge-gtk2 ewsdocker/ckaptain:0.1.2-gtk3
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/ckaptain-0.1.2-gtk3:/root \
               --name=ckaptain-0.1.2-gtk3 \
           ewsdocker/ckaptain:0.1.2-gtk3 lms-setup  

optional step (clean up the docker images):

    docker rmi ewsdocker/ckaptain:edge-gtk3  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/ckaptain:0.1.2-gtk3  

</ul>  

____  

**ckaptain:edge-gtk2**  
<ul>

_edge-gtk2_ is the Docker tag for the GitHub development version, and future Docker release tag, 0.1.2-gtk2.

    docker pull ewsdocker/ckaptain:edge-gtk2
    docker tag ewsdocker/ckaptain:edge-gtk2 ewsdocker/ckaptain:0.1.2-gtk2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/ckaptain-0.1.2-gtk2:/root \
               --name=ckaptain-0.1.2-gtk2 \
           ewsdocker/ckaptain:0.1.2-gtk2 lms-setup  

optional step (clean up the docker images):

    docker rmi ewsdocker/ckaptain:edge-gtk2  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/ckaptain:0.1.2-gtk2  

</ul>  

