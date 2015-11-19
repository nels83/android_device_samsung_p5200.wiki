    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>

    <!-- Modified projects -->
      <remove-project name="CyanogenMod/android_frameworks_base" />
      <project path="frameworks/base" name="nels83/android_frameworks_base" remote="github" revision="stable/cm-12.1-YOG7D" />

      <remove-project name="CyanogenMod/android_frameworks_native" />
      <project path="frameworks/native" name="nels83/android_frameworks_native" remote="github" revision="stable/cm-12.1-YOG7D" />

      <remove-project name="platform/hardware/intel/common/libmix" />
      <project path="hardware/intel/common/libmix" name="nels83/android_hardware_intel_common_libmix" remote="github" revision="android-5.1.1_r26" />

      <remove-project name="platform/hardware/intel/common/omx-components" />
      <project path="hardware/intel/common/omx-components" name="nels83/android_hardware_intel_common_omx-components" remote="github" revision="android-5.1.1_r26" />

      <remove-project name="platform/hardware/intel/img/psb_video" />
      <project path="hardware/intel/img/psb_video" name="nels83/android_hardware_intel_img_psb_video" remote="github" revision="android-5.1.1_r26" />

    <!--  <remove-project name="CyanogenMod/android_external_busybox" />
      <project path="external/busybox" name="nels83/android_external_busybox" remote="github" revision="stable/cm-12.1-YOG4P" /> -->

    <!-- Dependencies -->
      <project path="hardware/samsung" name="CyanogenMod/android_hardware_samsung" remote="github" revision="stable/cm-12.1-YOG7D" />
      <project path="packages/apps/SamsungServiceMode" name="CyanogenMod/android_packages_apps_SamsungServiceMode" remote="github" revision="stable/cm-12.1-YOG7D" />

    <!-- Device projects -->
      <project path="device/samsung/p5200" name="nels83/android_device_samsung_p5200" remote="github" revision="cm-12.1" />
      <project path="device/samsung/p5210" name="nels83/android_device_samsung_p5210" remote="github" revision="cm-12.1" />
      <project path="device/samsung/p5220" name="nels83/android_device_samsung_p5220" remote="github" revision="cm-12.1" />

      <project path="kernel/samsung/santos10" name="nels83/android_kernel_samsung_santos10" remote="github" revision="cm-12.1" />

      <project path="vendor/samsung/p52xx" name="nels83/proprietary_vendor_samsung_p52xx" remote="github" revision="cm-12.1" />

    </manifest>