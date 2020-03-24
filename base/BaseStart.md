
__Preliminary Documentation__ - 2019-12-12
____  
__ldc-base: The LDC (Linux Docker Container) Base Framework project.__  
____  

<a name="install"></a><b>Installing ldc-base:dbase</b>

The following scripts will download the selected <b>ldc-base:dbase</b> image, create a container, setup and populate the directory structures, and create the run-time scripts.  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

<dl>
 <dt>ldc-base:dbase-0.1.0-b1</dt>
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
      --name=ldc-base-dbase-0.1.0-b1 \  
    ewsdocker/ldc-base:dbase-0.1.0-b1  

    docker stop ldc-base-dbase-0.1.0-b1  

 <dl>
  <dt><a name="tests"></a>Simple tests</dt>
  <dd>
   <ol>
    <li>Copy the docker command above (<a href=#install>Installing ldc-base:dbase</a>) and paste it into a docker host command line to create a temporary docker container named <i>ldc-base-dbase-0.1.0-b1</i>.</li>  
    <li>At the host command line, enter the following command to connect to the running daemon and run the internal <i>bash</i> command:

    docker exec -it ldc-base-dbase-0.1.0-b1 bash

  </li>
  <li>From the container console, enter the <b>exit</b> command to exit the container shell  
  </li>  
  <li>Stop (and remove) the daemon:  

    docker stop ldc-base-dbase-0.1.0-b1  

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


