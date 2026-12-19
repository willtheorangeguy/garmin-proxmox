# Usage

## Host list

Open a host to see its node and guests. Check the guest ID and status, then compare CPU, RAM and disk histories. Look at uptime to spot recent restarts.

## Missing guest

Clear Hide stopped guests and refresh before looking for a guest to start. The gateway skips templates. Check pve_host and id labels on guest and resource series.

## Navigation

| Action | Touch | Buttons |
| --- | --- | --- |
| Scroll | Swipe vertically | UP or DOWN |
| Open | Tap a row | START |
| Return | Swipe right | BACK |
| Refresh | Tap the list footer | Hold UP and select Refresh |

Hold UP on a row and choose **Pin / unpin**. At the top level, hold UP and select **Favourites** to find pinned rows. On readings with history, choose a graph covering one hour, 24 hours or seven days.

## Guest controls

1. On the gateway run `Configure.cmd host` with a restricted PVE account, then `Configure.cmd grant` for `proxmox` and the exact guest ID and name.
2. Replace the watch token with the new grant token and turn on **Enable controls**. Refresh the guest list.
3. Hold UP on the eligible row. Select Start, Shutdown or Reboot on the guest status row. Shutdown requests a graceful shutdown.
4. Check the target and confirm. Hold UP and open **Task status** to check completion.

!!! warning "Unknown result"
    Check PVE task history before retrying. The gateway blocks repeated requests for an outstanding unknown operation.
