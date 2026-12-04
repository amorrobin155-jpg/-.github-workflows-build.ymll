name: Build Orengeos APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: android-actions/setup-android@v3
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7
      - name: Write project files and build
        run: |
          mkdir -p $GITHUB_WORKSPACE/proj && cd $GITHUB_WORKSPACE/proj
          mkdir -p $(dirname settings.gradle.kts)
          cat > settings.gradle.kts <<'EOF_FILE'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "OrengeosLauncher"
          include(":app")
          EOF_FILE
          mkdir -p $(dirname build.gradle.kts)
          cat > build.gradle.kts <<'EOF_FILE'
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          EOF_FILE
          mkdir -p $(dirname app/build.gradle.kts)
          cat > app/build.gradle.kts <<'EOF_FILE'
          plugins { id("com.android.application"); id("org.jetbrains.kotlin.android") }
          android {
              namespace = "com.orengeos.launcher"
              compileSdk = 34
              defaultConfig { applicationId = "com.orengeos.launcher"; minSdk = 26; targetSdk = 34; versionCode = 1; versionName = "1.0" }
              compileOptions { sourceCompatibility = JavaVersion.VERSION_17; targetCompatibility = JavaVersion.VERSION_17 }
              kotlinOptions { jvmTarget = "17" }
          }
          EOF_FILE
          mkdir -p $(dirname app/src/main/AndroidManifest.xml)
          cat > app/src/main/AndroidManifest.xml <<'EOF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <queries>
                  <intent>
                      <action android:name="android.intent.action.MAIN" />
                      <category android:name="android.intent.category.LAUNCHER" />
                  </intent>
              </queries>
              <application android:label="Orengeos" android:supportsRtl="true"
                  android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:launchMode="singleTask" android:stateNotNeeded="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.HOME" />
                          <category android:name="android.intent.category.DEFAULT" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_FILE
          mkdir -p $(dirname app/src/main/java/com/orengeos/launcher/MainActivity.kt)
          cat > app/src/main/java/com/orengeos/launcher/MainActivity.kt <<'EOF_FILE'
          package com.orengeos.launcher

          import android.app.Activity
          import android.content.Intent
          import android.graphics.Color
          import android.graphics.Typeface
          import android.graphics.drawable.Drawable
          import android.graphics.drawable.GradientDrawable
          import android.os.Bundle
          import android.text.TextUtils
          import android.view.Gravity
          import android.view.View
          import android.view.ViewGroup
          import android.widget.*

          class MainActivity : Activity() {
              private class App(val label: String, val intent: Intent, val icon: Drawable)

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)
                  window.statusBarColor = Color.TRANSPARENT
                  val dp = resources.displayMetrics.density
                  fun px(v: Int) = (v * dp).toInt()

                  val root = LinearLayout(this).apply {
                      orientation = LinearLayout.VERTICAL
                      setPadding(px(20), px(64), px(20), px(24))
                      background = GradientDrawable(
                          GradientDrawable.Orientation.TOP_BOTTOM,
                          intArrayOf(0xFF120D1F.toInt(), 0xFF5A2338.toInt(), 0xFFE2561D.toInt())
                      )
                  }
                  root.addView(TextClock(this).apply {
                      format24Hour = "HH:mm"; format12Hour = "HH:mm"
                      textSize = 64f; setTextColor(Color.WHITE)
                      typeface = Typeface.create("sans-serif-light", Typeface.NORMAL)
                  })
                  root.addView(TextClock(this).apply {
                      format24Hour = "EEEE, d MMMM"; format12Hour = "EEEE, d MMMM"
                      textSize = 16f; setTextColor(Color.WHITE)
                  })

                  val pm = packageManager
                  val launcherIntent = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
                  val apps = pm.queryIntentActivities(launcherIntent, 0)
                      .filter { it.activityInfo.packageName != packageName }
                      .mapNotNull { r ->
                          pm.getLaunchIntentForPackage(r.activityInfo.packageName)
                              ?.let { App(r.loadLabel(pm).toString(), it, r.loadIcon(pm)) }
                      }
                      .sortedBy { it.label.lowercase() }

                  val grid = GridView(this).apply {
                      numColumns = 4
                      verticalSpacing = px(18)
                      setSelector(android.R.color.transparent)
                      setPadding(0, px(32), 0, 0)
                      adapter = object : BaseAdapter() {
                          override fun getCount() = apps.size
                          override fun getItem(i: Int) = apps[i]
                          override fun getItemId(i: Int) = i.toLong()
                          override fun getView(i: Int, v: View?, p: ViewGroup?): View =
                              LinearLayout(this@MainActivity).apply {
                                  orientation = LinearLayout.VERTICAL
                                  gravity = Gravity.CENTER_HORIZONTAL
                                  addView(ImageView(context).apply {
                                      setImageDrawable(apps[i].icon)
                                      layoutParams = LinearLayout.LayoutParams(px(56), px(56))
                                  })
                                  addView(TextView(context).apply {
                                      text = apps[i].label; textSize = 12f
                                      setTextColor(Color.WHITE); maxLines = 1
                                      ellipsize = TextUtils.TruncateAt.END
                                      gravity = Gravity.CENTER
                                  })
                              }
                      }
                      setOnItemClickListener { _, _, i, _ -> startActivity(apps[i].intent) }
                  }
                  root.addView(grid, LinearLayout.LayoutParams(-1, 0, 1f))
                  setContentView(root)
              }

              // A launcher is the home screen, so Back does nothing here.
              @Deprecated("Deprecated in Java")
              override fun onBackPressed() {}
          }
          EOF_FILE
          gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: orengeos-apk
          path: proj/app/build/outputs/apk/debug/*.apk# -.github-workflows-build.ymll
