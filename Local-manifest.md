    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>

    <!-- Modified projects -->
      <remove-project name="CyanogenMod/android_frameworks_native" />
      <project path="frameworks/native" name="nels83/android_frameworks_native.git" remote="github" revision="cm-12.1" />

      <remove-project name="CyanogenMod/android_packages_apps_SetupWizard" />
      <project path="packages/apps/SetupWizard" name="nels83/android_packages_apps_SetupWizard.git" remote="github" revision="cm-12.1" />

      <remove-project name="platform/hardware/intel/common/libmix" />
      <project path="hardware/intel/common/libmix" name="nels83/android_hardware_intel_common_libmix.git" remote="github" revision="cm-12.1" />

      <remove-project name="platform/hardware/intel/img/psb_headers" />
      <project path="hardware/intel/img/psb_headers" name="nels83/android_hardware_intel_img_psb_headers.git" remote="github" revision="ilot-5.1" />

      <remove-project name="platform/hardware/intel/img/psb_video" />
      <project path="hardware/intel/img/psb_video" name="nels83/android_hardware_intel_img_psb_video.git" remote="github" revision="cm-12.1" />

    <!-- TWRP for CM -->
      <remove-project name="CyanogenMod/android_bootable_recovery" />
      <project path="bootable/recovery" name="nels83/android_bootable_recovery.git" remote="github" revision="cm-12.1" />

    <!-- Dependencies -->
      <project path="hardware/samsung" name="CyanogenMod/android_hardware_samsung" remote="github" revision="cm-12.1" />

    <!-- Device projects -->
      <project path="kernel/samsung/santos10" name="nels83/android_kernel_samsung_santos10.git" remote="github" revision="cm-12.1" />
      <project path="device/samsung/p5200" name="nels83/android_device_samsung_p5200.git" remote="github" revision="cm-12.1" />
      <project path="device/samsung/p5210" name="nels83/android_device_samsung_p5210.git" remote="github" revision="cm-12.1" />
      <project path="device/samsung/p5220" name="nels83/android_device_samsung_p5220.git" remote="github" revision="cm-12.1" />
      <project path="vendor/samsung/p52xx" name="nels83/android_vendor_samsung_p52xx.git" remote="github" revision="cm-12.1" />

    </manifest>