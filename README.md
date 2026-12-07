# PlatanoLabs/eas-build-action

Super-speedy Expo builds on GitHub Actions, without needing to pay for EAS. Currently only optimized for iOS.

## Performance

| Runner | First Run | Est. Cost (first) | Second Run (cached) | Est. Cost (cached) |
|--------|-----------|-------------------|---------------------|-------------------|
| `macos-26` | 23m 43s | $1.90 | **12m 10s** | **$0.97** |
| `macos-26-xlarge` | 9m 1s | $1.44 | **5m 5s** | **$0.81** |

> Based on $0.08/min for `macos-26` and $0.16/min for `macos-26-xlarge`

## Usage

```yaml
name: Build
on: push

jobs:
  build:
    runs-on: macos-26
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: 24
      
      - run: npm install 
      
      - uses: PlatanoLabs/eas-build-action@v0.2.1
        id: build
        with:
          expo-token: ${{ secrets.EXPO_TOKEN }}
          platform: ios
          profile: production
      
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: ios-build
          path: ${{ steps.build.outputs.build-path }}
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `expo-token` | ✅ | | Expo authentication token |
| `platform` | ✅ | | `ios` or `android` |
| `profile` | ✅ | | EAS build profile name |
| `disable-ccache` | | `false` | Disable ccache for iOS builds |
| `eas-cli-version` | | `latest` | `eas-cli` version or dist-tag to run (e.g. `28.2.0`) |
| `working-directory` | | `.` | Project directory |

## Outputs

| Name | Description |
|------|-------------|
| `build-path` | Full path to the generated build artifact |
