# Installing
1. Download and install cuwo (http://cuwo.org/#about)
2. Download the CuBolt source (https://github.com/UserXXX/CuBolt/archive/master.zip)
3. Extract the archive and navigate to the "cubolt" directory
4. Copy (or move) the "cubolt" directory to cuwos "scripts" directory
5. Edit cuwos base.py (it's inside the "config" directory). You need to adapt the scripts entry to this form:<br>
 scripts = ['log', 'cubolt', # other scripts following<br>
 ]
6. Launch the server, it should say something like<br>
 [CB] Initializing CuBolt...<br>
 ...<br>
 [CB] Done (Xs).<br>
<br>
If any errors occur during the process open an issue [here](https://github.com/UserXXX/CuBolt/issues).
