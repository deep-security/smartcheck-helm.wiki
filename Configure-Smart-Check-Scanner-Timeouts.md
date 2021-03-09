The scanner timeouts for imageScan, malwareScan, contentScan, and vulnerabilityScan can be configured by editing your overrides.yaml. This is especially recommended if a large image is causing a scanner to timeout with `error retrieving scan results`.

## Override Scanner Timeouts
Add the following to your overrides.yaml and change the timeout values where applicable:

```yaml
scan:
  contentScan:
    timeout: 5m
  imageScan:
    timeout: 10m
  malwareScan:
    timeout: 1m
  vulnerabilityScan:
    timeout: 5m
```

Note that the current example values in the above configuration are the default settings for each scanner if not overridden. Other values may include a number followed by 'h' for hours, 'm' for minutes, and 's' for seconds. For example, a value of '50m' would be equal to 50 minutes. '2.5h' would be equal to 2 hours and 30 minutes.