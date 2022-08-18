## KneadData QualityControl stage
### Log file abruptly ends, with no helpful error message in sight
A very likely out of memory scenario. Check to see if this error only happens to the largest sample files. If yes, increase memory used or setup maxRetries settings on Terra. 

## PAPI error code 9

Very common error message from Terra's side. Their own troubleshooting documentation gives a [very good explanation](https://support.terra.bio/hc/en-us/articles/360039299991-Error-message-PAPI-error-code-9). Might be caused by multiple reasons:

### Out of memory

Often characterised with a "out of memory" message. There are cases where the log file abruptly ends which suggests an out of memory error as well.

### Wrong command given

An invalid command given which causes a non 0 exit status will give this error as well. The log file or console output will usually show an error message followed by the delocalization message.

## PAPI error code 14

Semi-common error message given by Terra. As of time of writing, error code 14 will only trigger when there is trouble setting up the docker image to run command. This mostly happens when Dockerhub's server does not respond to Terra's download requests. 

Mostly a temporary error. A rerun should solve this problem. As a failsafe the .wdl script should have a `maxRetries` property set up to deal with this problem.

