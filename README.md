# update_google_chrome_stable
(date: 2026_09_02)

Check for and install any new version of google_chrome_stable on Mageia Linux.

This command checks for any new version of google_chrome_stable rpm on the Google urpmi repository.
If a new version is available then it is downloaded, it's digital signature is checked, and it is installed using "rpm -ivh".

The update_google_chrome script logs its actions into ~/logs/${log_filename} so user can track exactly what it does.

Typical use: 

a) copy the script into ~/bin/update_google_chrome_stable

b) confirm it is executable: ls -l 2026_09_02_10:40_update_google_chrome_stable_log
   If not: chmod 755  ~/bin/update_google_chrome_stable
   
c) If user is already configured to use /bin/sudo then skip this step.
   Otherwise, configure sudo to allow user to su. See also: https://wiki.mageia.org/en/Configuring_sudo
   
d) Open a second terminal (tab) and run "ls ~/logs".
   If you have no ~/logs that is OK, It will be created when update_google_chrome_stable is run.
   
e) In the first terminal. run: ~/bin/update_google_chrome_stable

f) in the second terminal, identify logfile with: ls ~/logs 
  and then run: tail -f ~/logs/${log_filename}
  
g) Switch back to first terminal and check if there is a sudo prompt to authenticate. If so authenticate.

h) Switch back to second terminal and monitor progress with the tail -f ~/logs/${log_filename}

Q: Why is this script useful? 

A: Recent releases of google_chrome_Stable rpms make use of ""boolean dependencies" implemented in RPM are not implemented in Mageia's urpmi.
( ref: https://rpm-software-management.github.io/rpm/manual/boolean_dependencies.html ).
The update_google_chrome_stable script uses "rpm -ivh" to install and circumvents the "boolean dependencies" issue.
