Atom-Hack's configuration is basically [mscdex's SSH2's][1] configuration with extra fields `type`, `remoteDir` and `autoPush`.

`autoPush` means if the Package should automatically upload the file to the remote server before validating. Uploading the file to the remote server is required to track changes on the remote end. Set this value to `false` if you are using VirtualMachine shared folders.

`remoteDir` should be the remote directory of the current Project on the remote server. Please make sure not to put a slash at the end of it.

An example configuration would be
```js
{
  "type":"remote",
  "host":"localhost",
  "username":"steel",
  "port":22,
  "privateKey":"/home/steel/.ssh/id_rsa",
  "remoteDir":"/var/www",
  "autoPush": true
}
```

You can also add SSH2's fields like `passphrase` if you private key requires one.

[1]:https://github.com/mscdex/ssh2