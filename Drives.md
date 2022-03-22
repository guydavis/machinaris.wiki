Machinaris supports optional drive monitoring with `smartctl` from inside the Docker container.

![Grid](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/drives_grid.png)

The grid view above is good for small farms, however a filterable table-view is available for those with many drives on many [Workers].

![Table](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/drives_table.png)

Work in-progress, see [#494](https://github.com/guydavis/machinaris/issues/494)...

Example for Unraid "Extra Parameters" field:

```
-h $HOSTNAME -v /run/udev:/run/udev:ro --cap-add SYS_RAWIO --device=/dev/sda --device=/dev/sdb --device=/dev/sdd --device=/dev/sde --device=/dev/sdg --device=/dev/sdh --device=/dev/sdi --device=/dev/sdo --device=/dev/sdq
``` 
