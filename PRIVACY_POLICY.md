# Privacy Policy — ALTRIVO

**Effective Date:** December 13, 2026  
**Last Updated:** December 13, 2026  
**Developer:** Spaghetti Coders  
**Application:** ALTRIVO (`com.spaghetticoders.altrivo`)  
**Contact Email:** spaghettiethical@gmail.com

## 1. Overview and Offline Processing

ALTRIVO is an offline Android document and image utility developed by Spaghetti Coders. Documents, images, camera captures and application preferences are processed locally on your device.

- **No Internet permission:** ALTRIVO does not request Internet or network-state permissions.
- **No accounts or servers:** Registration and sign-in are not required. Spaghetti Coders does not operate backend servers that receive your files or app usage data.
- **No advertising or tracking:** ALTRIVO does not include advertising, analytics, behavioral tracking or automated remote crash-reporting services.

## 2. Information We Do Not Collect

Through the ALTRIVO application, Spaghetti Coders does not collect, transmit, sell, rent or share:

- Personal identification details, such as names, phone numbers, email addresses or account credentials.
- Documents, spreadsheets, presentations, PDFs, photos or edited images processed in the app.
- Location data, device identifiers, advertising IDs, contacts or app usage analytics.

If you voluntarily contact us by email, we receive your email address and any information you choose to include. We use this information to respond to and manage your inquiry. Support correspondence is retained as reasonably necessary to address the inquiry or meet applicable legal obligations. You may contact us to request deletion of such correspondence, subject to applicable legal requirements. Please avoid sending confidential documents unless necessary.

## 3. Local File Processing and Storage Access

ALTRIVO uses Android's Storage Access Framework (SAF) rather than requesting broad device storage permissions.

- **Selecting files:** You explicitly select the documents and images you want to process. Where supported, ALTRIVO may retain read access to selected files to support the conversion workflow.
- **Saving files:** Converted documents and images can be exported to files or folders you select using Android's system file picker.
- **Local conversion:** PDF generation, PDF page extraction, supported Office document conversions (DOCX, PPTX and XLSX), image format conversion, resizing and editing are performed on your device.

Android's file picker may offer access to third-party storage providers, including cloud storage. Any downloading, uploading or synchronization performed by those providers is governed by their own privacy policies and your settings. ALTRIVO does not itself upload your files to developer-operated servers.

## 4. Camera Permission

ALTRIVO requests camera permission when you choose to use the camera capture feature. Camera hardware is optional, and you can decline permission and continue using the file-picker features.

Captured photos are processed locally and may be stored temporarily in the app's private cache for editing and conversion. ALTRIVO does not request device location permission or add GPS coordinates to camera captures. Temporary captures may be removed when discarded or during cache cleanup.

You can revoke camera permission at any time through Android's application settings.

## 5. Image Metadata (EXIF)

When using the Image Converter, you can control how supported image metadata is retained in converted outputs:

- **Strip All:** Removes supported metadata, including camera information, capture timestamps and GPS metadata. This is the default option.
- **Keep Camera & Date:** Retains supported camera and date information while removing GPS metadata.
- **Keep Camera, Date & GPS:** Retains supported metadata, including existing GPS information, when explicitly selected.

Metadata handling depends on the input and output formats. These options apply to the Image Converter and should not be interpreted as a guarantee that every conversion workflow removes all metadata. Review files before sharing sensitive information.

## 6. Temporary Files, Retention and Data Deletion

ALTRIVO may create temporary files in app-private storage during importing, conversion, camera capture, editing, previewing and sharing. It may also maintain a local thumbnail cache and store preferences, such as whether onboarding has been completed.

Temporary files may be removed when no longer needed or during periodic cleanup operations. Stale working files may remain until the next applicable cleanup operation. Android may also clear cached files when device storage is low.

You can manage locally stored data by:

- Deleting exported files using your device's file manager or the relevant storage provider.
- Clearing temporary cache through Android **Settings → Apps → ALTRIVO → Storage & cache**.
- Clearing application storage to reset local preferences and remove app-private data.
- Uninstalling ALTRIVO to remove its app-private data.

Files exported outside ALTRIVO's private storage are not automatically deleted when the application is uninstalled. Copies retained by external apps or storage providers must be managed separately.

## 7. Android Backup and Device Transfer

ALTRIVO is configured to disable Android application backup and exclude app-private data from supported Android cloud backup and device-transfer mechanisms. Actual behavior may depend on the Android version and device manufacturer.

Files you export to user-selected locations remain subject to your device, storage provider and cloud synchronization settings.

## 8. External File Sharing and Viewing

ALTRIVO uses Android's FileProvider to grant temporary access to files when you explicitly choose to open or share them with another application. The provider is not publicly exported and is restricted to the app's designated sharing cache.

If you choose an external viewer, email client, messaging application or cloud storage provider, that service's handling of your files is governed by its own privacy policy and terms. ALTRIVO does not control copies retained or transmitted by those services.

## 9. Diagnostic Logging and Security

ALTRIVO's internal diagnostic logger is disabled in release builds. The application uses Android's app-private storage and permission mechanisms to limit access to working files.

Although these measures are intended to protect your information, no storage or processing method can guarantee absolute security. Android, Google Play or your device manufacturer may independently process diagnostic information according to their own services, settings and privacy policies.

## 10. Third-Party Libraries

ALTRIVO uses open-source libraries for local functionality, including AndroidX Jetpack, Core SplashScreen, Jetpack Compose, CameraX, DataStore, ExifInterface, Coil and PdfBox-Android. Some dependencies may include networking-related components, but ALTRIVO does not request Internet permission or use those components to transmit your files or usage data.

Third-party attributions and licenses are available within the application under **About & Legal → Open Source Licenses**.

## 11. Children's Privacy

ALTRIVO does not collect personal information through the application from users of any age, including children under 13 or the applicable age of digital consent in their jurisdiction. If you believe a child has provided personal information directly to us through support correspondence, please contact us so we can address the matter appropriately.

## 12. Changes to This Privacy Policy

We may update this Privacy Policy to reflect application changes, legal requirements or security improvements. Updated versions will be made available in the application and on our public Privacy Policy page, with a revised effective or last-updated date as appropriate.

## 13. Contact Us

If you have questions, concerns or requests regarding this Privacy Policy or ALTRIVO's privacy practices, please contact:

- **Developer:** Spaghetti Coders
- **Email:** spaghettiethical@gmail.com

For privacy-related concerns or data protection inquiries, please use the email address provided above.
