The Dynex SDK can either either be installed as a local package or used within a provided Jupyter Lab in the cloud:

# Use the Dynex SDK in the hosted Jupyter Lab

You simply open the URL pointing to your Jupyter Lab environment which is already pre-configured with your account details.

# Use the Dynex SDK package on your local machine

## 1. Install the Dynex SDK package locally:

The Dynex SDK can be installed with

```
pip install dynex
```

## 2. Configure dynex.ini

In your welcome message, you will receive your ```API_ENDPOINT```, ```API_KEY``` and ```API_SECRET```. Please create and place the configuration file ```dynex.ini``` in the same folder where you are going to run your python programs. Please generate the file ```dynex.ini``` and update the values with the information provided:

```
[DYNEX]
API_ENDPOINT = <YOUR API ENDPOINT>
API_KEY = <YOUR API KEY>
API_SECRET = <YOUR API SECRET>

[FTP_COMPUTING_FILES]
ftp_hostname = <YOUR COMPUTING FILE UPLOAD FTP HOSTNAME>
ftp_username = <USERNAME>
ftp_password = <PASSWORD>
ftp_path =
downloadurl = <DOWNLOAD URL TO COMPUTING FILES>

[FTP_SOLUTION_FILES]
ftp_hostname = <YOUR SOLUTION FILE FTP HOSTNAME>
ftp_username = <USERNAME>
ftp_password = <PASSWORD>
```

Your computing data will be handled on your environment on your FTP server. You will need a (also publicly with HTTP GET reachable) FTP server where your computation files are being hosted and samples are being collected from the Dynex platform. It is possible to define two separate FTP servers with different access permissions. The process of a computation and the transfer of files works as followed:

1. Create a python program for your requirement
2. The Dynex Sampler is being invoked on the mainnet
3. For sampling, the computation file is being uploaded to [FTP_COMPUTING_FILES][ftp_host]
4. Workers download the computation files from [FTP_COMPUTING_FILES][downloadurl] with HTTP GET
5. Once workers complete their computations, samples are being uploaded to [FTP_SOLUTION_FILES]
6. The Dynex Sampler is collecting assignments from [FTP_SOLUTION_FILES]
7. Once all requested num_reads have been collected, the computing job is finished

Example ```dynex.ini```:

```
[DYNEX]
API_ENDPOINT = <YOUR API ENDPOINT>
API_KEY = <YOUR API KEY>
API_SECRET = <YOUR API SECRET>

[FTP_COMPUTING_FILES]
ftp_hostname = ftp.yourserver.com
ftp_username = user@yourserver.com
ftp_password = **********
ftp_path =
downloadurl = https://files.yourserver.com/

[FTP_SOLUTION_FILES]
ftp_hostname = ftp.yourserver.com
ftp_username = user@yourserver.com
ftp_password = **********
```

## 3. Verify dynex.ini settings and enable the Dynex SDK

To start sampling with the Dynex SDK, you need to perform a test to verify that your dynex.ini settings are correct. The command ```dynex.test()``` function performs a BMQ model generation, uploads it to the provided FTP endpoint, validates if workers can access computation files and verifies the connectivity to the solution FTP endpoint:

```
import dynex
dynex.test()
```

All tests need to run successfully, otherwise you have to revise your configuration:

```
[DYNEX] TEST: dimod BQM construction...
[DYNEX] PASSED
[DYNEX] TEST: Dynex Sampler object...
[DYNEX] PASSED
[DYNEX] TEST: uploading computing file...
[DYNEX] PASSED
[DYNEX] TEST: submitting sample file...
[DYNEX] PASSED
[DYNEX] TEST: retrieving samples...
[DYNEX] PASSED
[DYNEX] TEST: worker access to computing files
[DYNEX] PASSED
[DYNEX] TEST RESULT: ALL TESTS PASSED
```

## 4. Verify API keys and monitor the status of your account

You can verify and monitor the usage of your Dynex SDK by using the following command:

```
import dynex
dynex.account_status()
```

This function verifies your API credentials and returns information about your limits and usage:

```
ACCOUNT: Dynex Devs
API SUCCESSFULLY CONNECTED TO DYNEX
-----------------------------------
ACCOUNT LIMITS:
MAXIMUM NUM_READS: 100,000
MAXIMUM ANNEALING_TIME: 10,000
MAXIMUM JOB DURATION: 60 MINUTES

USAGE:
TOTAL USAGE: 60,000,000 / 1,000,000,000 ( 6.0 %) NUM_READS x ANNEALING_TIME
```

Each account is being setup with a maximum amount of ```num_reads``` and ```annealing_time```. Based on your deposited balance, you also have a contingent of usage. If you exceed one of these limits, an error is thrown from the Dynex sampler.

You are ready to use the Dynex SDK to compute on the Dynex Platform