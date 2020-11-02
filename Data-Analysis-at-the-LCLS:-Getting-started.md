Data analysis at the LCLS is relatively well documented across several Wiki's. The goal of this Wiki will then be to provide startup information, provide links to existing Wikis, and contact information for the computing group.

# Getting Started
The first thing you'll need to start analyzing data on the LCLS servers is a SLAC UNIX computer account. There is a page with a How-To guide for making this account [here](https://lcls.slac.stanford.edu/computer-accounts). You'll need some help from the POC of your specific beamtime if you're not SLAC/Stanford personnel. Have them email the address on the linked page requesting for you to get access to the [User Portal](https://userportal.slac.stanford.edu/). From there, you can request and set up your UNIX account.

Once this is set up, you will be able to get onto LCLS psana servers, the ones used for all LCLS data analysis, via the pslogin server.

# Where's the data stored?
Data at the LCLS is stored on the psana servers. These are accessed by SSH (Secure Socket Shell) from the pslogin servers. The pslogin servers must first be accessed before logging into the psana server. 

## How do I ... SSH into pslogin?
SSH is done from the terminal on Mac / Linux machines. Simply type
```bash
ssh -X USERNAME@pslogin.slac.stanford.edu
```
The -X command allows the remote server to open GUI windows on your local computer. This is done using an xwindows server.

On Windows, the best option is to use two pieces software called [Putty](https://www.putty.org/) and [Xming](https://sourceforge.net/projects/xming/). In Putty, set the hostname to pslogin.slac.stanford.edu, the port to 22, and the connection type to SSH. Then in the settings, go to /Connection/SSH/X11 and enable X11 forwarding and specify localhost:0 as the X display location. Now, save the session for future use and open the connection. You'll be prompted for a username and password, then you're in! Remember to run Xming if you'd like to view remote GUIs on your local desktop.

## How do I ... SSH into psana?
Once your SSH'd into pslogin, simply type
```bash
ssh -X psana
```
To access psana.

## What's the difference between pslogin and psana?
pslogin has access to the internet, so you can use development software like GIT from that server.
psana has no internet access, but can access the experimental data.

# How's the data stored?
At the LCLS, the data is stored in a data format developed in house: XTC. The XTC files may be automatically converted to HDF5 (an open source, science-focused format) but this takes a LONG time. The HDF5 to XTC conversion is initiated manually from the [PSWWW data manager](#PSWWW).

During an experiment, data is logged during a user specified run. Within a run, data is saved on a shot-by-shot basis, ie. one fire of the x-rays = one shot or, rather, event.

**IMPORTANT:** The data location has changed due to the recent NFS migration!

The data is stored at /cds/data/psdm/HUTCHNAME/EXPERIMENTNAME/xtc for XTC files and /cds/data/psdm/HUTCHNAME/EXPERIMENTNAME/h5 for h5 files.

## How do I read XTC files?
XTC files may be read directly using the psana python libraries available on the psana servers. A tutorial example is available in the [LCLS wiki](https://confluence.slac.stanford.edu/display/PSDM/Event+Iteration).

## How do I read HDF5 files?
HDF5 files can be read by Matlab and several different python libraries (numpy, pandas, etc).

## Can I download these files?
Yes, but you probably do not want to download the raw files as they are very large. You can access any of your files on the psana server by SFTP'ing (Secure File Transfer Protocol) into psexport.slac.stanford.edu. On Windows, FileZilla is my preferred FTP software.

# PSWWW
[PSWWW](https://pswww.slac.stanford.edu) is the hub for access to the data manager, the confluence wiki pages, and the JupyterHub analysis software.

## Data manager
The [data manager](https://pswww.slac.stanford.edu/apps/portal/select_experiment.php) shows the experiments you have access to and links to their elogs, run tables, and file manager.

### ELOG
The elog contains a runtable as well as information documented by the experimental team during the beamtime.
### Runtables
The runtables enable you to quickly review what the experimentals parameters for a given run were.
### File manager
The file manager provides details on which XTC files are currently on the disk drives (data is moved to tape storage after about 1-2 months) and provides the XTC to HDF5 converion tool.

## Confluence
Confluence is a collection of wikis detailing the experimental equipment available at the LCLS, experimental conditions, server status, and [psana documentation](https://confluence.slac.stanford.edu/display/PSDM/LCLS+Data+Analysis).

## JupyterHub
JupyterHub provides a GUI analysis enviroment for Python similar to Matlab. SLAC allows you to run a JupyterHub server from psana to allow for data analysis. Note that you do not need to SSH into the psana servers to use this tool. Here is the direct link to your [JupyterHub server](https://pswww.slac.stanford.edu/jupyterhub/hub/home).

## Wait, there are no experiments listed in the data manager for me to access?!?!
You must request access from the experiment PI to obtain data access. They can do this from the data manager by adding your unix account to the list of collaborators. If you are reading this Wiki, you likely want access to xppl2816 and xppx29516 from Mike Glownia (jglownia@slac.stanford.edu) or cxic00318 from Meng Liang (mliang@slac.stanford.edu).

# Who to contact when something goes horribly, horribly wrong?
pcds-help@slac.stanford.edu will be able to resolve any general issues for you. (They're also really nice and quick to respond!) For specific issues (controls, DAQ, IT infrastructure), see https://confluence.slac.stanford.edu/pages/viewpage.action?pageId=94179364

I'd suggest emailing them right off the bat to ask for your unix account to be converted to the bash shell. (Default is the csh shell which is an outdated terminal shell).
