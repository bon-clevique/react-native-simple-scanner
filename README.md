# react-native-simple-scanner

[![npm version](https://img.shields.io/npm/v/react-native-simple-scanner.svg)](https://www.npmjs.com/package/react-native-simple-scanner)
[![npm downloads](https://img.shields.io/npm/dm/react-native-simple-scanner.svg)](https://www.npmjs.com/package/react-native-simple-scanner)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/bon-clevique/react-native-simple-scanner/blob/master/CONTRIBUTING.md)

A lightweight and simple barcode/QR code scanner for React Native with Fabric View support.

## Features

- 🚀 **Lightweight**: Bundle size <2MB
- 📱 **iOS Support**: iOS 15.1+ with the React Native 0.84.1 development baseline (Android coming in Phase 2)
- 🔧 **Simple API**: Easy to use, minimal setup
- 🎯 **TypeScript**: Full TypeScript support with strict mode
- ⚡ **Fabric View**: React Native new architecture support
- 📸 **Multiple Formats**: QR Code, EAN-13, EAN-8, CODE-128, UPC-A, UPC-E, Code-39

## Installation

```bash
pnpm add react-native-simple-scanner
# or
npm install react-native-simple-scanner
# or
yarn add react-native-simple-scanner
```

### iOS Setup

1. Install pods:

```bash
cd ios && pod install && cd ..
```

2. Add camera permission to `Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>This app needs camera access to scan barcodes</string>
```

## Usage

### Basic Example

```tsx
import React, { useState } from 'react';
import { View, Text, Alert } from 'react-native';
import {
  BarcodeScannerView,
  type BarcodeResult,
} from 'react-native-simple-scanner';

export default function App() {
  const handleBarcodeScanned = (result: BarcodeResult) => {
    Alert.alert(
      'Barcode Scanned',
      `Type: ${result.type}\nData: ${result.data}`
    );
  };

  return (
    <View style={{ flex: 1 }}>
      <BarcodeScannerView
        barcodeTypes={['qr', 'ean13']}
        onBarcodeScanned={handleBarcodeScanned}
        style={{ flex: 1 }}
      />
    </View>
  );
}
```

### With Flash Control

```tsx
import React, { useState } from 'react';
import { TouchableOpacity, Text } from 'react-native';
import { BarcodeScannerView } from 'react-native-simple-scanner';

export default function App() {
  const [flashOn, setFlashOn] = useState(false);

  return (
    <>
      <BarcodeScannerView
        barcodeTypes={['qr']}
        onBarcodeScanned={(result) => console.log(result)}
        flashEnabled={flashOn}
        style={{ flex: 1 }}
      />
      <TouchableOpacity onPress={() => setFlashOn(!flashOn)}>
        <Text>Toggle Flash</Text>
      </TouchableOpacity>
    </>
  );
}
```

### Error Handling

```tsx
import { Linking, Alert } from 'react-native';
import {
  BarcodeScannerView,
  ScannerError,
  ScannerErrorCode,
} from 'react-native-simple-scanner';

<BarcodeScannerView
  barcodeTypes={['qr']}
  onBarcodeScanned={(result) => console.log(result)}
  onError={(error: ScannerError) => {
    if (error.code === ScannerErrorCode.PERMISSION_DENIED) {
      Alert.alert(
        'Camera Permission Required',
        'Please enable camera access in Settings',
        [
          { text: 'Cancel', style: 'cancel' },
          { text: 'Open Settings', onPress: () => Linking.openSettings() },
        ]
      );
    } else {
      Alert.alert('Error', error.message);
    }
  }}
/>;
```

### With Scan Interval Control

```tsx
import { BarcodeScannerView } from 'react-native-simple-scanner';

<BarcodeScannerView
  barcodeTypes={['qr']}
  onBarcodeScanned={(result) => console.log(result)}
  scanInterval={2000} // Prevent duplicate scans for 2 seconds
  style={{ flex: 1 }}
/>;
```

### With Camera Ready Callback

```tsx
import { BarcodeScannerView } from 'react-native-simple-scanner';

<BarcodeScannerView
  barcodeTypes={['qr']}
  onBarcodeScanned={(result) => console.log(result)}
  onCameraReady={() => {
    console.log('Camera is ready!');
  }}
  style={{ flex: 1 }}
/>;
```

### With Camera Permission Helpers

```tsx
import React, { useEffect, useState } from 'react';
import { View, Text, ActivityIndicator } from 'react-native';
import {
  BarcodeScannerView,
  checkCameraPermission,
  requestCameraPermission,
  type PermissionStatus,
} from 'react-native-simple-scanner';

export default function App() {
  const [permissionStatus, setPermissionStatus] =
    useState<PermissionStatus>('not-determined');
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const checkPermission = async () => {
      const status = await checkCameraPermission();
      setPermissionStatus(status);
      setLoading(false);

      if (status !== 'granted') {
        const granted = await requestCameraPermission();
        setPermissionStatus(granted ? 'granted' : 'denied');
      }
    };

    checkPermission();
  }, []);

  if (loading) {
    return <ActivityIndicator />;
  }

  if (permissionStatus !== 'granted') {
    return <Text>Camera permission required</Text>;
  }

  return (
    <BarcodeScannerView
      barcodeTypes={['qr']}
      onBarcodeScanned={(result) => console.log(result)}
      style={{ flex: 1 }}
    />
  );
}
```

### With Camera Status Change

```tsx
import React, { useState } from 'react';
import { View, Text, ActivityIndicator } from 'react-native';
import {
  BarcodeScannerView,
  type CameraStatus,
} from 'react-native-simple-scanner';

export default function App() {
  const [cameraStatus, setCameraStatus] =
    useState<CameraStatus>('initializing');

  return (
    <View style={{ flex: 1 }}>
      {cameraStatus === 'initializing' && (
        <View
          style={{
            position: 'absolute',
            top: 0,
            left: 0,
            right: 0,
            bottom: 0,
            justifyContent: 'center',
            alignItems: 'center',
          }}
        >
          <ActivityIndicator />
          <Text>Preparing camera...</Text>
        </View>
      )}

      {cameraStatus === 'permission-required' && (
        <View
          style={{
            position: 'absolute',
            top: 0,
            left: 0,
            right: 0,
            bottom: 0,
            justifyContent: 'center',
            alignItems: 'center',
          }}
        >
          <Text>Camera permission required</Text>
        </View>
      )}

      <BarcodeScannerView
        barcodeTypes={['qr']}
        onBarcodeScanned={(result) => console.log(result)}
        onCameraStatusChange={setCameraStatus}
        style={{ flex: 1 }}
      />
    </View>
  );
}
```

### With Scanning Pause/Resume

```tsx
import React, { useState } from 'react';
import { View, Button, Alert } from 'react-native';
import { BarcodeScannerView } from 'react-native-simple-scanner';

export default function App() {
  const [isScanning, setIsScanning] = useState(true);

  const handleBarcodeScanned = (result) => {
    setIsScanning(false); // Pause scanning

    Alert.alert('Scanned', result.data, [
      { text: 'Scan Again', onPress: () => setIsScanning(true) },
    ]);
  };

  return (
    <View style={{ flex: 1 }}>
      <BarcodeScannerView
        barcodeTypes={['qr']}
        onBarcodeScanned={handleBarcodeScanned}
        isScanning={isScanning}
        style={{ flex: 1 }}
      />
    </View>
  );
}
```

### With Bounding Box Overlay

```tsx
import React, { useState } from 'react';
import { View, StyleSheet } from 'react-native';
import {
  BarcodeScannerView,
  type BarcodeResult,
} from 'react-native-simple-scanner';

export default function App() {
  const [highlightBox, setHighlightBox] = useState<
    BarcodeResult['bounds'] | null
  >(null);

  const handleBarcodeScanned = (result: BarcodeResult) => {
    if (result.bounds) {
      setHighlightBox(result.bounds);

      // Clear highlight after animation
      setTimeout(() => setHighlightBox(null), 500);
    }

    console.log('Scanned:', result.data);
  };

  return (
    <View style={{ flex: 1 }}>
      <BarcodeScannerView
        barcodeTypes={['qr']}
        onBarcodeScanned={handleBarcodeScanned}
        style={{ flex: 1 }}
      />

      {highlightBox && (
        <View
          style={[
            styles.highlight,
            {
              left: highlightBox.x,
              top: highlightBox.y,
              width: highlightBox.width,
              height: highlightBox.height,
            },
          ]}
        />
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  highlight: {
    position: 'absolute',
    borderWidth: 2,
    borderColor: '#00FF00',
    backgroundColor: 'transparent',
  },
});
```

## API Reference

### `BarcodeScannerView`

Main component for scanning barcodes.

#### Props

| Prop                   | Type                              | Default      | Description                                                                  |
| ---------------------- | --------------------------------- | ------------ | ---------------------------------------------------------------------------- |
| `barcodeTypes`         | `BarcodeType[]`                   | `['qr']`     | Array of barcode types to detect                                             |
| `onBarcodeScanned`     | `(result: BarcodeResult) => void` | **Required** | Callback fired when a barcode is scanned                                     |
| `flashEnabled`         | `boolean`                         | `false`      | Enable/disable flashlight                                                    |
| `onError`              | `(error: ScannerError) => void`   | -            | Callback fired when an error occurs                                          |
| `scanInterval`         | `number`                          | `1000`       | Minimum interval between scanning the same barcode (ms). Set to 0 to disable |
| `onCameraReady`        | `() => void`                      | -            | Callback fired when camera is ready                                          |
| `onCameraStatusChange` | `(status: CameraStatus) => void`  | -            | Callback fired when camera status changes                                    |
| `isScanning`           | `boolean`                         | `true`       | Whether barcode detection is active                                          |
| `style`                | `ViewStyle`                       | -            | Component style                                                              |
| `testID`               | `string`                          | -            | Test ID for testing purposes                                                 |

### Types

#### `BarcodeType`

```typescript
type BarcodeType =
  'qr' | 'ean13' | 'ean8' | 'code128' | 'upc-a' | 'upc-e' | 'code-39';
```

#### `BarcodeResult`

```typescript
interface BarcodeResult {
  type: BarcodeType;
  data: string;
  timestamp: number;
  bounds?: {
    x: number;
    y: number;
    width: number;
    height: number;
  };
}
```

#### `ScannerError`

```typescript
class ScannerError extends Error {
  code: ScannerErrorCode;
  message: string;
}
```

#### `ScannerErrorCode`

```typescript
enum ScannerErrorCode {
  CAMERA_UNAVAILABLE = 'CAMERA_UNAVAILABLE',
  PERMISSION_DENIED = 'PERMISSION_DENIED',
  CONFIGURATION_FAILED = 'CONFIGURATION_FAILED',
  UNKNOWN = 'UNKNOWN',
}
```

#### `PermissionStatus`

```typescript
type PermissionStatus = 'granted' | 'denied' | 'not-determined';
```

#### `CameraStatus`

```typescript
type CameraStatus = 'initializing' | 'ready' | 'error' | 'permission-required';
```

### Helper Functions

#### `checkCameraPermission()`

Check current camera permission status without prompting the user.

On Android this returns `granted` or `denied`; `denied` also includes permission that has never been requested. Call `requestCameraPermission()` before mounting the scanner when access is not granted. A rejected request (including “never ask again”) resolves to `false`; users can grant access later in system settings. The iOS statuses remain unchanged.

```typescript
import { checkCameraPermission } from 'react-native-simple-scanner';

const status = await checkCameraPermission();
// Returns: 'granted' | 'denied' | 'not-determined'
```

#### `requestCameraPermission()`

Request camera permission from the user.

```typescript
import { requestCameraPermission } from 'react-native-simple-scanner';

const granted = await requestCameraPermission();
// Returns: boolean (true if granted, false otherwise)
```

### Testing

Use the provided Jest mock module for testing:

```typescript
import { setupMocks, simulateScan, resetMocks } from 'react-native-simple-scanner/mocks';

// In jest.setup.js
setupMocks();

// In test file
describe('ScannerScreen', () => {
  beforeEach(() => {
    resetMocks();
  });

  it('handles barcode scan', () => {
    render(<ScannerScreen />);

    simulateScan({
      type: 'ean13',
      data: '9784873117324',
      timestamp: Date.now(),
    });

    expect(screen.getByText('ISBN detected!')).toBeTruthy();
  });
});
```

## Supported Barcode Types

- **QR Code** (`qr`): QR codes
- **EAN-13** (`ean13`): European Article Number (13 digits)
- **EAN-8** (`ean8`): European Article Number (8 digits)
- **CODE-128** (`code128`): Code 128 barcodes
- **UPC-A** (`upc-a`): Universal Product Code Version A (12 digits)
- **UPC-E** (`upc-e`): Universal Product Code Version E (6 digits)
- **Code-39** (`code-39`): Code 39 barcodes

## Requirements

- The development and native-build baseline is React Native 0.84.1 with React 19.3.1 and the New Architecture (Fabric).
- With this baseline, iOS >= 15.1 and Xcode >= 16.1 are required by React Native. The podspec uses React Native's `min_ios_version_supported`, so the minimum follows the host app's React Native version.
- Node.js must satisfy `^22.23.4 || ^24.22.1 || ^26.12.1`. These floors include the [October 2026 Node.js security fixes](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases), including the eMudhra CA update. The RN 0.88 Android and iOS consumer builds verify Node.js 26.15.0. Development and the remaining CI jobs are pinned to Node.js 24.24.0 in `.nvmrc` and both `.tool-versions` files. This repository enables `engine-strict` to reject incompatible Node.js versions during dependency installation; consumers receive the published `engines.node` requirement, whose enforcement depends on their package-manager settings.
- Android remains experimental: minimum SDK 24, compile SDK >= 36, AGP >= 8.9.1, and JDK 17. CameraX is pinned consistently to 1.6.2 and the bundled ML Kit barcode model to 17.3.0. Permission helpers use `PermissionsAndroid`. `isScanning={false}` pauses detection while keeping the preview, and `barcodeTypes={[]}` disables detection. Backgrounding or detaching the view releases its own camera use cases; resuming or reattaching restores the selected formats and flash setting. Android readiness and error callbacks follow native camera state.
- TypeScript 6.0.3 is used for validation. Older React Native and TypeScript versions are not covered by the current checks.

The wildcard peer dependencies allow host apps to choose their React and React Native versions; they do not guarantee compatibility with every version. A successful typecheck or Codegen run does not verify camera capture or barcode recognition on a device.

The Node.js floors are a security baseline checked on 2026-11-01, not a guarantee against future vulnerabilities. When a later security release arrives, update the affected `engines.node` floors in both package manifests and the development pins together. Dependency audits do not check the Node.js executable itself.

### Compatibility checks (2026-11-02)

| React Native / React       | Checks                                                                                                                                                                             |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.84.1 / 19.2.4            | Library build, typecheck, JS and Android lifecycle unit tests, Android Release build, iOS Simulator build, iOS and Android Codegen                                                 |
| 0.88.1 / official template | Packed-package consumer typecheck with TypeScript 6 and `skipLibCheck: true`, Android Release build and lifecycle unit tests, iOS Simulator Release build, iOS and Android Codegen |

The RN 0.88.1 iPhone Release build was also checked on an iPhone 16 Pro: preview, QR/EAN-13/EAN-8/Code 128 results and torch switching were confirmed. Android camera preview, recognition, torch and device-specific lifecycle behavior have **not** been verified on hardware; code review, unit tests and successful native builds do not establish those results. With `skipLibCheck: false`, RN 0.88.1 reports errors in its own generated declarations; the scanner's declarations resolve without private React Native imports.

## Troubleshooting

### Camera Permission Issues

Make sure you have added `NSCameraUsageDescription` to your `Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>This app needs camera access to scan barcodes</string>
```

### Camera Not Starting

- Ensure you're testing on a real device (simulator doesn't support camera)
- Check that camera permissions are granted in Settings
- Verify that `Info.plist` contains the camera usage description

### Build Errors

If you encounter build errors:

1. Clean build folders:

```bash
pnpm clean
```

2. Reinstall pods:

```bash
cd ios && pod install && cd ..
```

3. Rebuild the project

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://clevique.app/"><img src="https://avatars.githubusercontent.com/u/251686758?v=4&size=100" width="100px" height="100px" alt="Clevique.app"/><br /><sub><b>Clevique.app</b></sub></a><br /><a href="https://github.com/Clevique/react-native-simple-scanner/commits?author=Clevique" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://bonbanbon.notion.site/About-bon-d9ae5bca197d46ec8566250a4ec8f062?pvs=4"><img src="https://avatars.githubusercontent.com/u/91051205?v=4&size=100" width="100px" height="100px" alt="bon.clevique"/><br /><sub><b>bon.clevique</b></sub></a><br /><a href="https://github.com/Clevique/react-native-simple-scanner/commits?author=bon-clevique" title="Code">💻</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!

## License

MIT

## Roadmap

- [ ] Android support (Phase 2)
- [ ] Additional barcode formats
- [ ] Custom overlay UI options
- [ ] Zoom control
