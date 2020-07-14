__Preliminary Documentation__ - 2020-06-14
____  
__ldc-base:dbase__  
____  

<a name="getting"></a><b>Getting the ldc-base:dbase image</b>
<hr />

<ul>
<a name="docker"></a><b>Downloading the Docker image></b>

A pre-built image of ldc-base:dbase is available from the Docker repository with the following command:

    docker pull ewsdocker/ldc-base:dbase-0.1.0-b2  

<hr />

<a name="build"></a><b>Building ldc-base:dbase</b>

The following script will build the <b>ldc-base:dbase</b> from the <b>ldc-framework:base</b> source on the local host.

 <dl>
  <dt>ldc-base:dbase-0.1.0-b2</dt>
  <dd>

    docker build \  
      --build-arg DNAME="BASE" \
      \
      --build-arg GOSU_REL="1.12" \
      --build-arg GOSU_VER="gosu-amd64" \
      --build-arg GOSU_HOST=http://alpine-nginx-pkgcache \
      \
      --build-arg BUILD_DAEMON="1" \
      --build-arg BUILD_TEMPLATE="daemon" \
      \
      --build-arg BUILD_NAME="ldc-base" \
      --build-arg BUILD_VERSION="dbase" \
      --build-arg BUILD_VERS_EXT="-0.1.0" \
      --build-arg BUILD_EXT_MOD="-b2" \
      \
      --build-arg FROM_REPO="ewsdocker" \
      --build-arg FROM_PARENT="ldc-core" \
      --build-arg FROM_VERS="dcore" \
      --build-arg FROM_EXT="-0.1.0" \
      --build-arg FROM_EXT_MOD="-b2" \
      \
      --build-arg LIB_VERSION="0.1.6" \
      --build-arg LIB_VERS_MOD="-b2" \
      --build-arg LIB_INSTALL="1" \
      \
      --build-arg LIB_HOST=http://alpine-nginx-pkgcache \
      --network=pkgnet \
      \
      --file Dockerfile \
      -t ewsdocker/ldc-base:dbase-0.1.0-b2  .

  </dd>
 </dl>  
 </ul>

<a name="install"></a><b>Installing ldc-base:dbase</b>

The following scripts will download the selected <b>ldc-base:dbase</b> image, create a container, setup and populate the directory structures, and create the run-time scripts.  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

<dl>
 <dt>ldc-base:dbase-0.1.0-b2</dt>
 <dd>
  
    docker run \  
      -d \  
      --rm \  
      \  
      -e LMS_HOME="${HOME}" \  
      -e LMS_BASE="${HOME}/.local" \  
      -e LMS_CONFIG="${HOME}/.config" \  
      \  
      -v ${HOME}/bin:/userbin \  
      -v ${HOME}/.local:/usrlocal \  
      -v ${HOME}/.config/docker:/conf \  
      -v ${HOME}/.config/docker/ldc-base-dbase-0.1.0:/root \  
      -v ${HOME}/.config/docker/ldc-base-dbase-0.1.0/workspace:/workspace \  
      \  
      --name=ldc-base-dbase-0.1.0-b2 \  
    ewsdocker/ldc-base:dbase-0.1.0-b2  

    docker stop ldc-base-dbase-0.1.0-b2  

 <dl>
  <dt><a name="tests"></a>Simple tests</dt>
  <dd>
   <ol>
    <li>Copy the docker command above (<a href=#install>Installing ldc-base:dbase</a>) and paste it into a docker host command line to create a temporary docker container named <i>ldc-base-dbase-0.1.0-b2</i>.</li>  
    <li>At the host command line, enter the following command to connect to the running daemon and run the internal <i>bash</i> command:

    docker exec -it ldc-base-dbase-0.1.0-b2 bash

  </li>
  <li>From the container console, enter the <b>exit</b> command to exit the container shell  
  </li>  
  <li>Stop (and remove) the daemon:  

    docker stop ldc-base-dbase-0.1.0-b2  

  </li>
  </dd>  
 </dl>  

</dl>  

______  
<a name="mapping"></a><b>Mapping docker host resources to the docker container</b>  

Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;/userbin&nbsp;</th>
   <td>~/bin</td>
  </tr>
  <tr>
   <th>&nbsp;/usrlocal&nbsp;</th>
   <td>~/.local</td>
  </tr>
  <tr>
   <th>&nbsp;/conf&nbsp;</th>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <th>&nbsp;/root&nbsp;</th>
   <td>~/.config/docker/ldc-base-dbase-0.1.0</td>
  </tr>
  <tr>
   <th>&nbsp;/workspace&nbsp;</th>
   <td>~/.config/docker/ldc-base-dbase-0.1.0/workspace</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;LMS_BASE&nbsp;</th>
   <td>set to same value as /usrlocal<br></td>
  </tr>
  <tr>
   <th>&nbsp;LMS_CONF&nbsp;</th>
   <td>set to ${HOME}/.config</td>
  </tr>
  <tr>
   <th>&nbsp;LMS_HOME&nbsp;</th>
   <td>${HOME}</td>
  </tr>
 </tbody>
</table>
</ul>  


