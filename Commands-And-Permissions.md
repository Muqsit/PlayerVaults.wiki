Command | Permission | Description
-|-|-
`/pv <number>` | `playervaults.vault.<number>` | Access your #`<number>` vault inventory
`/pv <number> <player>` | `playervaults.others.view` | Allows you to view other players' vault inventories
|| `playervaults.others.edit` | Allows you to edit other players' vault inventories


## Permission Grouping
If you want to grant a player access to 30 vaults (/pv 1, /pv 2, .../pv 30) and don't want to go through the annoyance of assigning 30 permissions, `permission-grouping.yml` is for you! Configure a permission (lets call it `vip.player`) in `permission-grouping.yml` like so:
```yaml
permissions:
  vip.player: 30
  vipplus.player: 50
```
Any player with the permission `vip.player` will now have access to the first 30 vaults.<br>
Any player with the permission `vipplus.player` will now have access to the first 50 vaults.<br>
And yes, you can configure as many _permission -> vaults_ mapping as you like.<br>

### Precautions while configuring permission grouping
ℹ️ **Don't forget** to set `enabled` to `true` in `permission-grouping.yml`.<br>
ℹ️ Careful with indentation!
| Incorrect | Correct |
| ------ | --------- |
| <pre>permissions:<br>vip.player: 30<br>vippp.player: 50</pre>|<pre>permissions:<br>  vip.player: 30<br>  vippp.player: 50</pre>|
