Hardware monitoring with Smartctl

Work in-progress, see [#494](https://github.com/guydavis/machinaris/issues/494)...

Example for Unraid "Extra Parameters" field:

```
-h $HOSTNAME -v /run/udev:/run/udev:ro --cap-add SYS_RAWIO --device=/dev/sda --device=/dev/sdb --device=/dev/sdd --device=/dev/sde --device=/dev/sdg --device=/dev/sdh --device=/dev/sdi --device=/dev/sdo --device=/dev/sdq
``` 
