1. Uninstall (if exist) previous versions of ANSYS Electronics

2. Install ANSYS Electronics 2021 R1 Win64
   Do not install ANSYS License Manager 2021 R1!
   When asked for licensing select "I have a new license file" > Next
   and browse to "ansyslmd.lic" in crack folder

3. Overwrite original <AnsysEM program folder> 
   (at setup by default C:\Program Files\AnsysEM) with cracked one

4. If you have environment variable ANSYSLIC_DIR make sure that it points
   to <AnsysEM program folder>\Shared Files\Licensing
   (at setup by default C:\Program Files\AnsysEM\Shared Files\Licensing )

5. Run "SolidSQUADLoaderEnabler.reg" and confirm to add info into Windows registry

6. REBOOT computer

7. REBOOT!

8. Enjoy

.param Rf1=10k
.param Rf2=20k
.param Rf3=50k

.STEP PARAM Rf LIST {Rf1} {Rf2} {Rf3}