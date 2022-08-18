## KneadData QualityControl stage
### Log file abruptly ends, with no helpful error message in sight
A very likely out of memory scenario. Check to see if this error only happens to the largest sample files. If yes, increase memory used or setup maxRetries settings on Terra. 

## PAPI error code 9

Very common error message from Terra's side. Their own troubleshooting documentation gives a [very good explanation](https://support.terra.bio/hc/en-us/articles/360039299991-Error-message-PAPI-error-code-9). Might be caused by multiple reasons:

### Out of memory

Often characterised with a "out of memory" message. There are cases where the log file abruptly ends which suggests a out of memory error as well.

### Wrong command given

An invalid command given which causes a non 0 exit status will give this error as well.

