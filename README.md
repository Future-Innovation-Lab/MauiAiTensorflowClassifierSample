# .NET MAUI TensorFlow Lite Image Classifier (Android)

On-device image classification sample built with .NET MAUI (.NET 8) and TensorFlow Lite. The app uses the device camera to capture a frame and classifies it with a bundled TensorFlow Lite model (`model.tflite`) and label map (`labels.txt`).

Important: This repository is provided for educational purposes only. It’s intended to help you learn patterns for using TensorFlow Lite with .NET MAUI and is not production-ready. Use at your own discretion.

The UI is implemented with a single page using CommunityToolkit.Maui CameraView. The top prediction is shown under the preview; if model confidence is below a threshold, the app shows “Not sure”.

## Highlights

- .NET MAUI app targeting Android (net8.0-android)
- On-device inference using TensorFlow Lite — no network required
- Camera capture via CommunityToolkit.Maui.Camera
- Simple MVVM pattern with a clean separation of UI, ViewModel, and platform service

## Requirements

- Windows with .NET 8 SDK
- Visual Studio 2022 (17.10+) with .NET MAUI workload, or the .NET CLI with Android tooling
- Android SDK + Emulator, or a physical Android device with USB debugging enabled
- JDK 17 (required by Android tooling)

## Getting started

1) Open the solution `MauiAiClassifierSampleSln.sln` in Visual Studio 2022 (recommended) or use the .NET CLI.

2) Restore and build the Android target (net8.0-android).

3) Deploy to an emulator or a physical device. The app will request the Camera permission on first use.

Notes:
- Permissions are declared in `Platforms/Android/AndroidManifest.xml` (`android.permission.CAMERA`).
- If the emulator shows a black preview, ensure the emulator has a virtual camera configured or use a physical device.

## How it works

- UI: `Views/CameraDetectView.xaml` hosts a `CameraView` (CommunityToolkit.Maui.Camera) and a “Classify” button.
- ViewModel: `ViewModels/CameraDetectViewModel.cs` handles image capture and invokes the classifier service. It picks the top prediction and displays the tag or “Not sure”.
- Classifier service: `Platforms/Android/TensorflowClassifier.cs` implements `IClassifier` and performs inference using a TensorFlow Lite Interpreter.
- Model assets: `Platforms/Android/Assets/model.tflite` and `Platforms/Android/Assets/labels.txt` are packaged with the app and loaded at runtime.

Inference details:
- The classifier reads the input tensor shape from the model and resizes the captured bitmap accordingly.
- Pixels are fed as RGB float values in the 0–255 range (no additional normalization is applied in this sample).
- The output is mapped to label indices from `labels.txt` and returned as a probability per label.

## Using the app

1) Launch the app and allow Camera permission when prompted.
2) Point the camera at the object you want to classify.
3) Tap “Classify” — the predicted label appears in the blue panel below the preview.

By default, the app shows the top prediction when its probability is >= 0.9; otherwise it shows “Not sure”. You can adjust this threshold in `CameraDetectViewModel.cs`.

## Replace the model (optional)

If you want to use a different TensorFlow Lite model:
- Replace `Platforms/Android/Assets/model.tflite` with your model.
- Update `Platforms/Android/Assets/labels.txt` to match your model’s output classes (one label per line, in output index order).
- Ensure the model’s first input tensor is an image tensor (the app will read its HxW and resize accordingly). If your model requires normalization or different channel order, add the appropriate pre/post-processing in `TensorflowClassifier.cs`.

## Project structure (excerpt)

```
MauiAiClassifierSampleSln.sln
README.md
MauiAiClassifierSample/
	App.xaml
	App.xaml.cs
	AppShell.xaml
	AppShell.xaml.cs
	MauiProgram.cs
	MauiAiClassifierSample.csproj
	Views/
		CameraDetectView.xaml
		CameraDetectView.xaml.cs
	ViewModels/
		CameraDetectViewModel.cs
	Services/
		IClassifier.cs
	Platforms/
		Android/
			TensorflowClassifier.cs
			AndroidManifest.xml
			Assets/
				labels.txt
				model.tflite
```

## Dependencies

- CommunityToolkit.Maui
- CommunityToolkit.Maui.Camera
- CommunityToolkit.Maui.MediaElement
- CommunityToolkit.Mvvm
- TensorFlow Lite runtime for .NET (via a TensorFlow Lite NuGet package)

All dependencies are listed in `MauiAiClassifierSample.csproj`.

## Troubleshooting

- Camera preview is black in the emulator: configure a virtual camera in the emulator settings or use a physical device.
- Build errors about Android SDK/NDK/JDK: ensure the Android workload is installed and JDK 17 is configured.
- App denies camera access: check Settings > Apps > [App Name] > Permissions and enable Camera.
- Wrong or “Not sure” predictions: confirm your `labels.txt` matches the model outputs and consider adding normalization/scaling to inputs in `TensorflowClassifier.cs`.

## Acknowledgements

This sample demonstrates a minimal, pragmatic pattern for running TensorFlow Lite models in a .NET MAUI Android app using the Community Toolkit’s camera controls.

## Disclaimer

This project is for educational purposes only and provided “as is,” without warranty of any kind. It may not follow all production best practices (security, accessibility, performance, privacy, or accuracy). Evaluate and harden before using in a production environment.

