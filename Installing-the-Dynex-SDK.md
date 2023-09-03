The Dynex SDK can either either be installed as a local package or used within a provided Jupyter Lab in the cloud:

## Use the Dynex SDK in the hosted Jupyter Lab

You simply open the URL pointing to your Jupyter Lab environment which is pre-configured for usage.

## Install the Dynex SDK package locally:

The Dynex SDK can be installed with

```
pip install dynexsdk
```

You will also need to place the configuration file in the same folder where you are running your python programs. Please generate the file ```dynex.ini``` and update the values with the information provided:

```
[DYNEX]
API_ENDPOINT = <YOUR API ENDPOINT>
API_KEY = <YOUR API KEY>
API_SECRET = <YOUR API SECRET>

[DIRECTORIES]
tmp = <SUB DIRECTORY TO TMP>
tmp_full = <FULL PATH TO TMP DIRECTORY>
solverpath = <PATH TO LOCAL ENGINE>

[FTP_COMPUTING_FILES]
ftp_hostname = <YOUR COMPUTING FILE UPLOAD FTP HOSTNAME>
ftp_username = <YOUR FTP UPLOAD USER>
ftp_password = <PASSWORD>
ftp_path =
downloadurl = <DOWNLOAD URL TO YOUR COMPUtING FILES>

[FTP_SOLUTION_FILES]
ftp_hostname = <YOUR SOLUTION FILE FTP HOSTNAME>
ftp_username = <USERNAME>
ftp_password = <PASSWORD>
```

You will need a publicly with HTTP GET reachable FTP server where your computation files are being hosted and samples are being collected from the Dynex platform. The process is as followed:

1. Create a python program for your requirement
2. The Dynex Sampler is being invoked on the mainnet
3. For sampling, The computation file is being uploaded to [FTP_COMPUTING_FILES][ftp_host ..]
4. Workers need to be able to download the computation files from [FTP_COMPUTING_FILES][downloadurl]
5. Once workers complete their computations, samples are being uploaded to [FTP_SOLUTION_FILES]
6. The Dynex Sampler is collecting assignments from [FTP_SOLUTION_FILES]
7. Once all requested num_reads have been collected, the computing job is finished
