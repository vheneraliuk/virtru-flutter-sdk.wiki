# Getting Started
## Install the SDK

Just add to your `pubspec.yaml`:

```yaml
dependencies:
  virtru_sdk:
    git:
      url: https://github.com/vheneraliuk/virtru-flutter-sdk.git
      ref: main
```

## Get an identity

So Alice, who should own your sensitive data? You, obviously!

Authenticate to associate your email address (e.g. `alice@example.com`) with any data you protect. **You cannot protect data without authenticating.** If the Virtru Platform doesn’t know who’s protecting data, no one would be able to access it later (when they’re also asked to authenticate).

The fastest way to authenticate on the server side is with an appId token. You can generate one from the Virtru Dashboard. If you need help, see detailed steps.

For safekeeping, don’t hard code your appID anywhere.

To protect your sensitive data, we’ll need a Virtru client. We’ll associate anything you encrypt with your email and appId. Let’s make sure your email and appId can create a valid Virtru client to make further SDK calls:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  print("Ready to protect!");
}
```

## Protect the sensitive data

Next, **decide your encryption options.** For now, it’s the file containing your sensitive data. In the future, this could include who else should have access and under what conditions.

```dart
  final inputFile = XFile("sensitive.txt");
  final outputFile = XFile("${inputFile.path}.tdf.html");
  final params = EncryptFileToFileParams(inputFile, outputFile);
```

Finally, encrypt the data:

```dart
  final encryptResult = await client.encryptFile(params);
```

Here is the complete source code:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final inputFile = XFile("sensitive.txt");
  final outputFile = XFile("${inputFile.path}.tdf.html");
  final params = EncryptFileToFileParams(inputFile, outputFile);

  final encryptResult = await client.encryptFile(params);

  final policyId = encryptResult.policyId;
  final protectedFile = encryptResult.result;

  print("PolicyID: $policyId");
  print("Encrypted file: ${await protectedFile.readAsString()}");

  client.dispose();
}
```

## Access the sensitive data

Now, let’s say you need to see your sensitive data again. Authenticate as `alice@example.com` again and you can decrypt the protected file:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final inputFile = XFile("sensitive.txt.tdf.html");
  final outputFile = XFile("sensitive_decrypted.txt");

  final decryptedFile = await client.decryptFile(inputFile, outputFile);

  print("Decrypted file: ${await decryptedFile.readAsString()}");

  client.dispose();
}
```

The decrypted file should match your original one with the sensitive data.

## Access the sensitive data anywhere

If you inspect the generated HTML file, you still won’t find your sensitive data. It stays protected. You can send that HTML file to another machine or anywhere you want. Only you will be able to access it. But how do you do that outside of this code?

We could build a whole set of functionality to authenticate, decrypt, and render files. Or we could **use Virtru’s Secure Reader**, which is built to do exactly that for thousands of security-conscious users every day. In fact, if you open that HTML file from the last step, it will redirect you to Secure Reader.

Secure Reader will ask you to authenticate. (You’re still Alice, aren’t you?)

![Secure Reader](https://www.virtru.com/hubfs/Dev%20Docs/auth.png)
And if you authenticate with the same email address you used to create the HTML file, you should be able to view it in Secure Reader:

![Secure Reader](https://www.virtru.com/hubfs/Dev%20Docs/decrypt.png)
Congrats Alice! **Your sensitive data is safe wherever it goes.**

# Authentication

Security starts with identity. You claim you’re Alice, but the Virtru SDK doesn’t know that. **We can’t protect or access data without an identity that’s responsible for protecting or accessing that data.** Otherwise, no one (or anyone) would be able to do whatever they want with your data. But we all have sensitive data to protect.

So how do you prove your identity to the Virtru SDK? We’re glad you asked, “Alice…”

Here are your options on the server-side:

* Use an appId Token from the Virtru Dashboard
* With Owner and organization/realm-scoped OIDC client credentials

## appId Token

Generate an appId from the [Virtru Dashboard](https://secure.virtru.com/dashboard#/settings). If you need help, [see detailed steps](https://www.virtru.com/developers/get-started#how-to-download-appid-token).

Key points about appId authentication:

* appIds expire in 120 days
* appIds are tied to your email address (i.e. your login to Virtru Dashboard)
* appIds **cannot be used** to encrypt or decrypt data on behalf of your app’s end users

For safekeeping, **don’t hard code your appID anywhere.**

A combination of email & appId can be used to create a Virtru client and make all other SDK calls:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  print("Ready to protect!");
}
```

## OIDC

For safekeeping, **don’t hard code your clientId and clientSecret anywhere.**

A combination of OIDC credentials can be used to create a Virtru client and make all other SDK calls:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const owner = "alice@example.com";
  const orgName = "YOUR_ORG_NAME";
  const clientId = "YOUR_CLIENT_ID";
  const clientSecret = "YOUR_CLIENT_SECRET";

  final client = Client.withOIDC(
      owner: owner,
      organizationName: orgName,
      clientId: clientId,
      clientSecret: clientSecret);

  print("Ready to protect!");
}
```

# Encryption
Now that the Virtru SDK knows you’re Alice, you can protect your first piece of data.

## Encryption Basics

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

## Encryption Lifecycle

That one little encrypt call did a lot of work behind the scenes to keep your sensitive data safe:

![Encryption Lifecycle](https://www.virtru.com/hubfs/Dev%20Docs/lifecycle.png)
* **Step 1:** Your app authenticates with Virtru's entity service. _This was when you proved you were `alice@example.com`._

* **Step 2:** Then, an encrypt call protects any given data as ciphertext. This ciphertext is local to where encrypt was called (a browser, end user device, or server). Although encrypt uses the open Trusted Data Format (TDF), you can save the ciphertext in a file format that you can open anywhere—HTML. _This was when your sensitive data became protected._

* **Step 3:** While an encrypt call keeps the protected data as local ciphertext, a secure decryption key travels back to Virtru’s key server for safe-keeping. But this key server doesn’t hand out keys to anyone… _This is why you don’t have to manage keys yourself._

* **Step 4:** While an encrypt call keeps the protected data as local ciphertext, the SDK saves the access controls for the protected data in Virtru’s access server. The access server determines if a particular authenticated user (Step 1) can access protected data (Step 2) using a decryption key (Step 3). _This is the crucial backend you don’t have to build or host. **It never has access to your local data**._

## Encrypted File Formats

We generated a `.tdf.html` file above. This is the SDK default, but not the only option. We also have
implementation of a zip file format called `.tdf`.

|                 | HTML Format                                              | ZIP Format                            |
| --------------- | -------------------------------------------------------- | ------------------------------------- |
| File Extension  | .tdf.html                                                | .tdf                                  |
| File Size       | File sizes less than 100 MB                              | Any file size                         |
| Decryption      | Any Virtru SDK                                           | Any Virtru SDK                        |
| User Experience | Open file anywhere to redirect to Virtru's Secure Reader | Drag & drop in Virtru's Secure Reader |

If you need a protected ZIP file, add it to the encrypt params and set the file extension:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final inputFile = XFile("sensitive.txt");
  final outputFile = XFile("${inputFile.path}.tdf.html");
  final params = EncryptFileToFileParams(inputFile, outputFile);

  client.setZipProtocol(true);

  final encryptResult = await client.encryptFile(params);

  final policyId = encryptResult.policyId;
  final protectedFile = encryptResult.result;

  print("PolicyID: $policyId");
  print("Encrypted file: ${await protectedFile.readAsString()}");

  client.dispose();
}
```

And you’ll have a ZIP file with the same level of protection as HTML, but the caveats in the table above.

# Decryption

Well Alice, the good news is, your first encrypted file is so safe, only you can decrypt it. Let’s confirm that with your protected file. Then, we’ll grant access to someone you trust.

## Meet Secure Reader, the easiest way to decrypt

Opening a protected HTML file will take you to Virtru’s Secure Reader.

![Secure Reader](https://www.virtru.com/hubfs/Dev%20Docs/auth.png)
Secure Reader will also ask you to authenticate. Again, no one trusts that you’re Alice. But trust us, it’s good for security. If Mallory tries to authenticate, he won’t see your sensitive data.

But if you authenticate, Secure Reader will render your file.

![Secure Reader](https://www.virtru.com/hubfs/Dev%20Docs/decrypt.png)
If Secure Reader can’t render the file, you will still be able to download it.

# Decrypting via SDK

Outside of Secure Reader, you can also decrypt a file via the SDK:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@nowhere.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");

  final sensitiveData = await client.decryptString(
    await encryptedFile.readAsString(),
  );

  print("Decrypted data: $sensitiveData");

  client.dispose();
}
```

## Allowing others to decrypt

But let’s say you wanted to share your sensitive data with your trusted colleague Bob, whose email is `bob@example.com`.

For existing files, you would grant access to `bob@example.com` and save the changes to the Virtru Platform.

```dart
  final encryptedFile = XFile("sensitive.txt.tdf.html");
  final policy = Policy();
  policy.shareWithUsers(["bob@example.com"]);
  client.updatePolicyForFile(policy, encryptedFile);
```

Now, `bob@example.com` should be able to view your sensitive data in Secure Reader (anywhere) or via the SDK decrypt call (in your apps).

# Access Controls

No one can predict the future. Access controls let you change your mind about who has access and under what conditions.

## Grant Access

Let’s say Bob enters your circle of trust. If you grant him access, he can decrypt your sensitive data.

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");
  
  final policy = Policy();
  policy.shareWithUsers(["bob@example.com"]);
  client.updatePolicyForFile(policy, encryptedFile);

  client.dispose();
}
```

You can also grant access before you encrypt:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final inputFile = XFile("sensitive.txt");
  final outputFile = XFile("${inputFile.path}.tdf.html");
  final params = EncryptFileToFileParams(inputFile, outputFile)
    ..shareWithUsers(["bob@example.com"]);

  final encryptResult = await client.encryptFile(params);

  final policyId = encryptResult.policyId;
  final protectedFile = encryptResult.result;

  print("PolicyID: $policyId");
  print("Encrypted file: ${await protectedFile.readAsString()}");

  client.dispose();
}
```

## Revoke Access

Let’s say Bob leaves your circle of trust. It’d be great if he no longer had access to your sensitive data. Revoke will prevent Bob from decrypting your sensitive data:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");

  final policy = Policy();
  policy.removeUsers(["bob@example.com"]);
  client.updatePolicyForFile(policy, encryptedFile);

  client.dispose();
}
```

You will still have access to your sensitive data.

## Revoke All Access

Let’s say you landed a new job Alice. Well done! But your circle of trust becomes outdated. Rather than removing every Bob from accessing your sensitive data, you can remove everyone with revoke all:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");
  client.revokeFile(encryptedFile);

  client.dispose();
}
```

You will still have access to your sensitive data.

## Expire Access

Some things aren’t meant to last. Your landlord, Trent, shouldn’t have access to the sensitive data in your lease forever. Let’s make sure your sensitive data expires in a year when your lease does:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");

  final policy = Policy();
  policy.setExpirationInDays(365);
  client.updatePolicyForFile(policy, encryptedFile);

  client.dispose();
}
```

You can also expire at a specific date and time:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");

  final policy = Policy();
  policy.setExpirationDate(DateTime.parse("2024-05-07T16:12:41Z"));
  client.updatePolicyForFile(policy, encryptedFile);

  client.dispose();
}
```

Expiration prevents everyone else on the policy from decrypting after that time. You will still have access.

Make the same expiration calls to update dates or times.

If you’re feeling permissive, you can always remove expiration too:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive.txt.tdf.html");

  final policy = Policy();
  policy.removeExpiration();
  client.updatePolicyForFile(policy, encryptedFile);

  client.dispose();
}
```

## Watermark Access

Trust doesn’t have to be absolute. If you want Bob to access your sensitive data, but discourage him from sharing it, you can enable watermarking:

```dart
import 'package:virtru_sdk/virtru_sdk.dart';

void main() async {
  const email = "alice@example.com";
  const appId = "APP_ID_FROM_DASHBOARD";

  final client = Client.withAppId(userId: email, appId: appId);

  final encryptedFile = XFile("sensitive_image.jpg.tdf.html");

  final policy = Policy();
  policy.setWatermarkEnabled(true);
  client.updatePolicyForFile(policy, encryptedFile);

  client.dispose();
}
```

This option only applies in Virtru’s Secure Reader, where Alice’s email address will always overlay the decrypted sensitive data.

To disable watermarking:

```dart
  final encryptedFile = XFile("sensitive_image.jpg.tdf.html");
  final policy = Policy();
  policy.setWatermarkEnabled(false);
  client.updatePolicyForFile(policy, encryptedFile);
```