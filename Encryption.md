Now that the Virtru SDK knows you’re Alice, you can protect your first piece of data.

### Encryption Basics

Before calling encrypt, you need to specify a few simple parameters.

You don’t need to include your email address when encrypting. You will already have access to anything you encrypt because you authenticated. But if you want anyone else to have access (like another one of your emails, `alice@nowhere.com`), you could include them here:

```dart
  const sensitiveData = "sensitive data";
  final params = EncryptStringParams(sensitiveData)
    ..shareWithUsers(["alice@nowhere.com"]);
```

Call encrypt and check out the resulting file:

```dart
  final encryptResult = await client.encryptString(params);

  final policyId = encryptResult.policyId;
  final encryptedData = encryptResult.result;

  print("PolicyId: $policyId");
  print("Encrypted data: $encryptedData");
```

Here's the complete source code:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  const sensitiveData = "sensitive data";
  final params = EncryptStringParams(sensitiveData)
    ..shareWithUsers(["alice@nowhere.com"]);

  final encryptResult = await client.encryptString(params);

  final policyId = encryptResult.policyId;
  final encryptedData = encryptResult.result;

  print("PolicyId: $policyId");
  print("Encrypted data: $encryptedData");

  client.dispose();
}
```

Now, your sensitive data is safe.