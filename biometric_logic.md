


``` dart 
implement biometric authentication

1. Add Dependency

// pubspec.yaml
dependencies:
  local_auth: ^2.3.0

2. Configure Android & iOS
Android – android/app/src/main/AndroidManifest.xml

<uses-permission android:name="android.permission.USE_BIOMETRIC"/>
<uses-permission android:name="android.permission.USE_FINGERPRINT"/>


iOS – ios/Runner/Info.plist
<key>NSFaceIDUsageDescription</key>
<string>We use Face ID to make login faster and more secure.</string>



✅ Fix for Android

Open your android/app/src/main/kotlin/.../MainActivity.kt and make sure it looks like this:

package com.example.yourapp

import io.flutter.embedding.android.FlutterFragmentActivity

class MainActivity: FlutterFragmentActivity() {
}



3. AuthController Update

Add biometric logic inside your existing AuthController:



import 'package:local_auth/local_auth.dart';

class AuthController extends GetxController {
  final LocalAuthentication auth = LocalAuthentication();

  RxBool isBiometricAvailable = false.obs;
  RxBool isAuthenticated = false.obs;

  @override
  void onInit() {
    super.onInit();
    checkBiometricSupport();
  }

  Future<void> checkBiometricSupport() async {
    try {
      final bool canCheck = await auth.canCheckBiometrics;
      final bool isDeviceSupported = await auth.isDeviceSupported();
      isBiometricAvailable.value = canCheck && isDeviceSupported;
    } catch (e) {
      debugPrint("Biometric check error: $e");
      isBiometricAvailable.value = false;
    }
  }

  Future<void> authenticateWithBiometrics() async {
    try {
      final bool didAuthenticate = await auth.authenticate(
        localizedReason: 'Scan your fingerprint or face to login',
        options: const AuthenticationOptions(
          biometricOnly: true,
          stickyAuth: true,
          useErrorDialogs: true,
        ),
      );

      if (didAuthenticate) {
        isAuthenticated.value = true;

        /// Example: navigate to Home if login succeeds
        Get.offAllNamed(RouteHelper.getHomeRoute());
      }
    } catch (e) {
      debugPrint("Biometric auth error: $e");
      isAuthenticated.value = false;
    }
  }
}


4. UI Example

You can now show a "Login with Fingerprint/Face ID" button conditionally:

Obx(() {
                    final _authController = Get.find<AuthController>();

                    if (!_authController.isBiometricAvailable.value) {
                      return SizedBox();
                    }
                    return IconButton(
                      onPressed: () =>
                          _authController.authenticateWithBiometrics(),
                      icon: Icon(Icons.fingerprint),
                    );
                  }),


```
