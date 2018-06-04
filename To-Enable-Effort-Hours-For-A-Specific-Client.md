you find the client id then do like

```
database time_oltp;
UPDATE informix.client SET  enable_effort_hours=1 WHERE client_id=1;
```