package com.hztool.quest;

import android.app.Activity;
import android.graphics.Color;
import android.graphics.Typeface;
import android.hardware.display.DisplayManager;
import android.os.Build;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;
import android.util.DisplayMetrics;
import android.view.Choreographer;
import android.view.Display;
import android.view.View;
import android.view.WindowManager;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.ScrollView;
import android.widget.SeekBar;
import android.widget.TextView;

import java.util.Locale;
import java.util.TreeSet;

/** Hz Tool: shows display info on Meta Quest and asks the system for a refresh rate. */
public class MainActivity extends Activity {

    private static final int BG = Color.rgb(18, 18, 24);
    private static final int CARD = Color.rgb(34, 36, 48);
    private static final int DIM = Color.rgb(170, 176, 192);
    private static final int ACCENT = Color.rgb(100, 175, 255);
    private static final int MATCH = LinearLayout.LayoutParams.MATCH_PARENT;
    private static final int WRAP = LinearLayout.LayoutParams.WRAP_CONTENT;

    private final Handler handler = new Handler(Looper.getMainLooper());
    private TextView hzNow, fpsNow, ratesText, deviceText, targetText, statusText;
    private SeekBar bar;
    private int targetHz = 90;
    private float liveFps = 0f;
    private long fpsStart = 0;
    private int fpsFrames = 0;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        buildUi();
        setTarget(targetHz);
        refreshInfo();
        DisplayManager dm = (DisplayManager) getSystemService(DISPLAY_SERVICE);
        dm.registerDisplayListener(displayListener, handler);
    }

    @Override
    protected void onResume() {
        super.onResume();
        fpsStart = 0;
        fpsFrames = 0;
        Choreographer.getInstance().postFrameCallback(frameCallback);
        refreshInfo();
    }

    @Override
    protected void onPause() {
        super.onPause();
        Choreographer.getInstance().removeFrameCallback(frameCallback);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        DisplayManager dm = (DisplayManager) getSystemService(DISPLAY_SERVICE);
        dm.unregisterDisplayListener(displayListener);
    }

    // ---------- screen ----------

    private void buildUi() {
        ScrollView scroll = new ScrollView(this);
        scroll.setBackgroundColor(BG);
        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        root.setPadding(dp(24), dp(24), dp(24), dp(24));
        scroll.addView(root);

        root.addView(label("Hz Tool", 34, Color.WHITE, true));
        root.addView(label("Refresh rate info and settings for Meta Quest", 16, DIM, false));

        LinearLayout now = card(root);
        now.addView(label("Refresh rate right now", 16, DIM, false));
        hzNow = label("-- Hz", 56, ACCENT, true);
        now.addView(hzNow);
        fpsNow = label("Live FPS: measuring...", 20, Color.WHITE, false);
        now.addView(fpsNow);
        ratesText = label("", 16, DIM, false);
        now.addView(ratesText);

        LinearLayout ask = card(root);
        ask.addView(label("Ask for a refresh rate (1 - 120 Hz)", 20, Color.WHITE, true));
        targetText = label("", 30, Color.WHITE, true);
        ask.addView(targetText);

        bar = new SeekBar(this);
        bar.setMax(119); // 0..119 means 1..120 Hz
        bar.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
            @Override
            public void onProgressChanged(SeekBar s, int progress, boolean fromUser) {
                if (fromUser) setTarget(progress + 1);
            }

            @Override
            public void onStartTrackingTouch(SeekBar s) { }

            @Override
            public void onStopTrackingTouch(SeekBar s) { }
        });
        ask.addView(bar);

        LinearLayout steps = row(ask);
        for (final int d : new int[]{-10, -1, 1, 10}) {
            addWeighted(steps, button((d > 0 ? "+" : "") + d, v -> setTarget(targetHz + d)));
        }
        LinearLayout presets = row(ask);
        for (final int hz : new int[]{72, 90, 120}) {
            addWeighted(presets, button(hz + " Hz", v -> setTarget(hz)));
        }
        LinearLayout go = row(ask);
        addWeighted(go, button("Apply", v -> applyTarget()));
        addWeighted(go, button("Reset to normal", v -> resetRate()));

        statusText = label("Pick a number, then press Apply.", 18, ACCENT, false);
        ask.addView(statusText);

        LinearLayout dev = card(root);
        dev.addView(label("Your headset", 20, Color.WHITE, true));
        deviceText = label("", 18, Color.WHITE, false);
        dev.addView(deviceText);

        LinearLayout about = card(root);
        about.addView(label("Good to know", 20, Color.WHITE, true));
        about.addView(label(
                "Quest screens don't go below 72 Hz in normal use, and Quest 3S stops at 120 Hz. "
                        + "Quest lets each app pick its own refresh rate while you are inside it, so a "
                        + "2D window like this one can only ask. The message under Apply tells you "
                        + "whether the headset really listened.",
                16, DIM, false));

        setContentView(scroll);
    }

    private void refreshInfo() {
        Display d = display();
        hzNow.setText(fmt(d.getRefreshRate()) + " Hz");

        TreeSet<Integer> rates = new TreeSet<>();
        for (Display.Mode m : d.getSupportedModes()) {
            rates.add(Math.round(m.getRefreshRate()));
        }
        StringBuilder sb = new StringBuilder();
        for (int r : rates) {
            if (sb.length() > 0) sb.append(", ");
            sb.append(r);
        }
        ratesText.setText(sb.length() == 0
                ? "This screen doesn't list its rates."
                : "Rates this screen lists: " + sb + " Hz");

        DisplayMetrics dm = new DisplayMetrics();
        d.getRealMetrics(dm);
        deviceText.setText("Device: " + Build.MANUFACTURER + " " + Build.MODEL
                + "\nAndroid: " + Build.VERSION.RELEASE + " (API " + Build.VERSION.SDK_INT + ")"
                + "\nScreen: " + dm.widthPixels + " x " + dm.heightPixels + " pixels"
                + "\nDPI: " + dm.densityDpi);
    }

    // ---------- refresh rate ----------

    private void setTarget(int hz) {
        targetHz = Math.max(1, Math.min(120, hz));
        bar.setProgress(targetHz - 1);
        targetText.setText(targetHz + " Hz"
                + (targetHz < 72 ? "   (Quest's lowest normal rate is 72)" : ""));
    }

    private void applyTarget() {
        final int asked = targetHz;
        final float before = display().getRefreshRate();
        setRequestedRate(asked);
        statusText.setText("Asked the headset for " + asked + " Hz. Checking...");
        handler.postDelayed(() -> {
            float now = display().getRefreshRate();
            refreshInfo();
            String live = String.format(Locale.US, " (live FPS %.1f)", liveFps);
            if (Math.abs(now - asked) < 1f) {
                statusText.setText("It worked! The screen is at " + fmt(now) + " Hz" + live);
            } else if (Math.abs(now - before) < 0.5f) {
                statusText.setText("Nothing changed. The headset stayed at " + fmt(now)
                        + " Hz, so Quest ignored the request." + live);
            } else {
                statusText.setText("The headset moved to " + fmt(now)
                        + " Hz, the closest it allows." + live);
            }
        }, 2500);
    }

    private void resetRate() {
        setRequestedRate(0f);
        statusText.setText("Cleared my request. The headset picks its normal rate.");
        handler.postDelayed(this::refreshInfo, 1500);
    }

    private void setRequestedRate(float hz) {
        WindowManager.LayoutParams lp = getWindow().getAttributes();
        lp.preferredRefreshRate = hz; // 0 means "no preference"
        getWindow().setAttributes(lp);
    }

    private final Choreographer.FrameCallback frameCallback = new Choreographer.FrameCallback() {
        @Override
        public void doFrame(long frameTimeNanos) {
            if (fpsStart == 0) {
                fpsStart = frameTimeNanos;
                fpsFrames = 0;
            } else {
                fpsFrames++;
                long elapsed = frameTimeNanos - fpsStart;
                if (elapsed >= 1_000_000_000L) {
                    liveFps = fpsFrames * 1_000_000_000f / elapsed;
                    fpsNow.setText(String.format(Locale.US, "Live FPS: %.1f", liveFps));
                    fpsStart = frameTimeNanos;
                    fpsFrames = 0;
                }
            }
            Choreographer.getInstance().postFrameCallback(this);
        }
    };

    private final DisplayManager.DisplayListener displayListener = new DisplayManager.DisplayListener() {
        @Override
        public void onDisplayAdded(int displayId) { }

        @Override
        public void onDisplayRemoved(int displayId) { }

        @Override
        public void onDisplayChanged(int displayId) {
            refreshInfo();
        }
    };

    // ---------- small helpers ----------

    private Display display() {
        Display d = null;
        try {
            if (Build.VERSION.SDK_INT >= 30) d = getDisplay();
        } catch (Exception ignored) { }
        if (d == null) d = getWindowManager().getDefaultDisplay();
        return d;
    }

    private static String fmt(float hz) {
        if (Math.abs(hz - Math.round(hz)) < 0.05f) return String.valueOf(Math.round(hz));
        return String.format(Locale.US, "%.1f", hz);
    }

    private int dp(int v) {
        return Math.round(v * getResources().getDisplayMetrics().density);
    }

    private TextView label(String s, int sp, int color, boolean bold) {
        TextView t = new TextView(this);
        t.setText(s);
        t.setTextSize(sp);
        t.setTextColor(color);
        if (bold) t.setTypeface(Typeface.DEFAULT_BOLD);
        t.setPadding(0, dp(4), 0, dp(4));
        return t;
    }

    private LinearLayout card(LinearLayout parent) {
        LinearLayout c = new LinearLayout(this);
        c.setOrientation(LinearLayout.VERTICAL);
        c.setBackgroundColor(CARD);
        c.setPadding(dp(18), dp(18), dp(18), dp(18));
        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(MATCH, WRAP);
        lp.topMargin = dp(16);
        parent.addView(c, lp);
        return c;
    }

    private LinearLayout row(LinearLayout parent) {
        LinearLayout r = new LinearLayout(this);
        r.setOrientation(LinearLayout.HORIZONTAL);
        parent.addView(r, new LinearLayout.LayoutParams(MATCH, WRAP));
        return r;
    }

    private void addWeighted(LinearLayout row, View v) {
        row.addView(v, new LinearLayout.LayoutParams(0, WRAP, 1f));
    }

    private Button button(String text, View.OnClickListener l) {
        Button b = new Button(this);
        b.setText(text);
        b.setTextSize(18);
        b.setAllCaps(false);
        b.setOnClickListener(l);
        return b;
    }
}
