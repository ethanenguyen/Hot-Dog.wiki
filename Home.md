Welcome to the Interview wiki!

**Question**: Please enumerate the various steps involved in an analytics project.

**Answer**: Following are the numerous steps involved in an analytics project:

    Understanding the business problem -> Gather requirements from stake holders 
    Build ETL pipeline
    Exploring and familiarizing with the data
    Preparing the data for modeling by means of detecting outlier values, transforming variables, treating missing values, et cetera
    Build baseline
    Running the model and analyzing the result for making appropriate changes or modifications to the model (an iterative step that repeats until the best possible outcome is gained)
    Validating the model using a new dataset
    Implementing the model and tracking the result for analyzing the performance of the same

# Math
* https://medium.com/@faizanahemad/grasping-machine-learning-with-mathematical-theory-resources-dc7bad63793d

# Data Science
* https://www.conordewey.com/blog/the-big-list-of-data-science-interview-resources/
* https://github.com/ethanenguyen/coding-interview-university
### Metrics
* https://www.dataschool.io/simple-guide-to-confusion-matrix-terminology/

# Statistics
* https://github.com/ethanenguyen/StatisticInference
* https://statquest.org/

# ML Algo
* https://github.com/ethanenguyen/ML-From-Scratch
* http://www.holehouse.org/mlclass/index.html
## Deep Learning Practice
* https://github.com/ethanenguyen/DeepLearningPractice
## ML Practice
* https://github.com/ethanenguyen/MachineLearningPractice

# ML System Design
* https://github.com/ethanenguyen/machine-learning-systems-design

* https://leetcode.com/discuss/interview-question/566057/Machine-Learning-System-Design-%3A-A-framework-for-the-interview-day

# LeetCode
* https://docs.google.com/document/d/1wUCqhVHydWiDk6FJdFLSMpgigNrGcs4OFZg0Wa7JGEw/edit

# Everything
* https://stanford.edu/~shervine/

# Hodge Podge
* https://towardsdatascience.com/over-100-data-scientist-interview-questions-and-answers-c5a66186769a
* https://github.com/ethanenguyen/120-DS-Interview-Questions
* https://www.gangboard.com/blog/machine-learning-interview-questions-and-answers
* https://towardsdatascience.com/top-30-data-science-interview-questions-7dd9a96d3f5c
* https://hackr.io/blog/data-science-interview-questions

# Linux

Oracle Virtual Box is a type 2 Hypervisor you can install on your home PC. Use and learn this instead of VMWare Desktop or VMWare Fusion. Read instructions and install it. Very easy to learn and install. Go to YouTube and search for videos on how to install and configure.

https://www.virtualbox.org 

For Open Source Operating Systems for Linux go to https://www.osboxes.org 

Learn Red Hat Linux 7.7 AND 8.0 . No need to learn RHEL 6.x because it will be sunset soon in November 2020. CentOS is the Community Distribution of Red Hat Linux and linux command set is similar but businesses use either Red Hat Enterprise Linux (RHEL) or SuSe Distribution.

Another Linux Distribution good to learn is Ubuntu.

As a bonus I am giving you my notes from decades on how to use vi or vim. “vim” is just visual interactive “modified” text editor on ALL UNIX/Linux servers. Learn and master this and do not go the easy way of use nano, gedit, or emacs. Good users with excellent “system administrator” skills always know vi editor.


vi Editor Commands cheat sheet (Practice….. practice…. Will make you very good using vi)

You always toggle between “command mode” and “edit mode” using ESC key.


A.	Quitting
`:x (Exit saving changes)`
`:q (Exit as long as no changes)`
`ZZ (Exit and save changes if any have been made)`
`:q! (Exit and ignore any changes)`
 
B.	Delete to end of file
`:.,d`
`:1,.d (delete to beginning of file)`
 
C.	Display/undisplay line numbers
`:set number`
`:set nonumber`
 
D.	Yank multiple copies of lines
`:mx`
`Move cursor to lines you want to yank`
`:y'x`
`You will yank lines by moving cursor`
`Do a 'p' to paste`
 
E.	Yank the current line
`yy`
`:y (yank current line where cursor is positioned)`
`yw (yank word)`
 
F.	Moving to top and bottom of file
`Shift G (bottom of file)`
`1G (top of file)`
 
G.	Search for strings
`/string (search forward for string)`
`?string (search back for string)`
 
 
H.	su check.conf
`/var/opt/OV/local/conf`
 
I.	Using systool to get WWPN (World Wide Port Name)
`# systool -c fc_host -v | grep "port_name"`
 
X.	Using systool to get WWNN (World Wide Node Name)
`# systool -c fc_host -v | grep "node_name"`
 
K.	Check if HBA card is installed 
`# lspci | grep -I fibre`
 
L.	yum commands
`yum help`
`yum list available (list all available packages)`
`yum list installed (list all installed pakages)`
`yum list all (list all installed and available packages)`
`yum list kernel (list installed and available kernel packages)`
`yum info vsftpd (list info about vsftpd package)`
`yum list deplist nfs-utils (list dependencies & packages providing them)`
`Yum repolist (display enabled software repos)`
`Yum grouplist (list names of installed and available package groups)`
`Yum groupinfo "Web Server" (Display description and contents of a package group`
`Yum check-update (Query repositories for available package updates)`
`Yum downgrade abc (downgrade the abc package to an earlier version)`
 
M.	Edit /etc/passwd, /etc/group
 
`# vipw -s (securely edits /etc/shadow as well and passwd file)`
 
`# vipw (securely edits /etc/passwd)`
 
`# vigr -s (securely edits /etc/group)`
 
N.	Yank or copy all text via vi editor and place it in a buffer
O.	`:%y`
