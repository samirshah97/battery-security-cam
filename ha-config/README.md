# Home Assistant config examples

Example automations for battery doorbell / camera MQTT devices.

Copy `packages/battery-security-cam.yaml` into your HA config and enable packages in `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

**Never commit real secrets.** Entity IDs must be updated after first device provisioning — see [docs/05-ha-integration.md](../docs/05-ha-integration.md).
