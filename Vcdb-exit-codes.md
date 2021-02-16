vcdb will exit with a code that indicates success or failure - and the manner of such failure as appropriate. The meaning for the exit codes are as below.

## 0 - success
no error has been encountered and the process has exited completing the requested task.

## -1  - an unhandled error
vcdb has encountered an error before or after processing the given request. See the error output for details.

It is unlikely for this error code to be emitted, as it means there is an error in the startup and shutdown process within vcdb.

## -2 - an error during execution
vcdb has encountered an error when processing the requested command and has exited. Review the error output for details. *Any created output maybe incomplete and should be discarded.*

Of all error codes this is the most likely as it covers the largest portion of time and code that will be executed to complete the given request.

## -3 - a registration error
The database product interface (e.g. vcdb.SqlServer.dll) has not registered all required types with vcdb and therefore continue.

This indicates that the library which provides vcdb with access to the database product has not registered all the dependencies that vcdb needs to execute.

