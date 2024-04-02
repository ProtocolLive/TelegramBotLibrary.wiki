1) First, you need to create an auxiliary object: `TblData`:
```php
$BotData = new TblData(
  $Token,
  $DirLogs,
  $TokenWebhook,
  $LogLevel,
  $TestServer,
  $LogHandler
);
```
2) Finally, you create the bot object:
```php
$Bot = new TelegramBotLibrary($BotData);
```
3) To register the webhook, use the `TgWebhook` object:
```php
$Webhook = new TblWebhook($BotData);
$Webhook->Set(
   Url: $Url,
   Updates: $Updates,
   TokenWebhook: $TokenWebhook
);
```
4) When an update occurs, the URL are called. In the file, get the data:
```php
$Webhook = $Bot->WebhookGet();
```
5) Now, detect the update type and do your thing:
```php
if($Webhook::class === TgText::class):
  //do something
endif;
```