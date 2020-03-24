
__Preliminary Documentation__ - 2019-12-12
____  
__ldc-base: The LDC (Linux Docker Container) Base Framework project.__  
____  

<a name="install"></a><b>Installing ldc-base:dgui</b>

The following scripts will download the selected <b>ldc-base:dgui</b> image, create a container, setup and populate the directory structures, and create the run-time scripts.  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

<dl>
 <dt>ldc-base:dgui-0.1.0-b1</dt>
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
      -v ${HOME}/.config/docker/ldc-base-dgui-0.1.0:/root \  
      -v ${HOME}/.config/docker/ldc-base-dgui-0.1.0/workspace:/workspace \  
      \  
      -e DISPLAY=unix${DISPLAY} \
      -v ${HOME}/.Xauthority:/root/.Xauthority \
      -v /tmp/.X11-unix:/tmp/.X11-unix \
      -v /dev/shm:/dev/shm \
      --device /dev/snd \
      \
      --name=ldc-base-dgui-0.1.0-b1 \  
    ewsdocker/ldc-base:dgui-0.1.0-b1  

    docker stop ldc-base-dgui-0.1.0-b1  

 <dl>
  <dt><a name="tests"></a>Simple tests</dt>
  <dd>
   <ol>
    <li>Copy the docker command above (<a href=#install>Installing ldc-base:dgui</a>) and paste it into a docker host command line to create a temporary docker container named <i>ldc-base-dgui-0.1.0-b1</i>.</li>  
    <li>At the host command line, enter the following command to connect to the running daemon and run the internal <i>bash</i> command:

    docker exec -it ldc-base-dgui-0.1.0-b1 bash

  </li>
 <li>From the container console, 
  <ul>
  <li>install a gui application, such as <b>leafpad</b>

    apt-get -y install leafpad  

   </li>  
   <li>start <i>leafpad</i>:

	leafpad

   </li>  
   <li>
	  A desktop window should appear containing the running <i>leafpad</i> application.  
   </li>
   <li>
	 When done testing, exit the <i>leafpad</i> application, then <b>exit</b> the container.
	</li>
   </ul>
  </li>  
  <li>Stop (and remove) the daemon:  

    docker stop ldc-base-dgui-0.1.0-b1  

  </li>
  </ul>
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
   <td>~/.config/docker/ldc-base-dgui-0.1.0</td>
  </tr>
  <tr>
   <th>&nbsp;/workspace&nbsp;</th>
   <td>~/.config/docker/ldc-base-dgui-0.1.0/workspace</td>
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
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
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

____  
<a name="x11"></a><b>About the X11 Server / GUI Stack</b>  

    -e DISPLAY=unix${DISPLAY} \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
    --device /dev/snd \


