package com.manish.ai;

import android.app.Activity;
import android.os.Bundle;
import android.speech.RecognizerIntent;
import android.speech.SpeechRecognizer;
import android.speech.RecognitionListener;
import android.content.Intent;
import android.widget.Button;
import android.widget.TextView;
import android.widget.LinearLayout;
import android.view.View;
import java.util.ArrayList;

public class MainActivity extends Activity {

    TextView status;
    SpeechRecognizer recognizer;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        LinearLayout layout = new LinearLayout(this);
        layout.setOrientation(LinearLayout.VERTICAL);
        layout.setPadding(30, 60, 30, 30);

        status = new TextView(this);
        status.setText("MANISH AI\nआपका स्मार्ट असिस्टेंट");
        status.setTextSize(25);

        Button mic = new Button(this);
        mic.setText("🎤 बोलकर काम करें");

        layout.addView(status);
        layout.addView(mic);
        setContentView(layout);

        recognizer = SpeechRecognizer.createSpeechRecognizer(this);

        mic.setOnClickListener(v -> listen());

        recognizer.setRecognitionListener(new RecognitionListener() {
            @Override
            public void onResults(Bundle results) {
                ArrayList<String> words =
                    results.getStringArrayList(
                        SpeechRecognizer.RESULTS_RECOGNITION);

                if (words != null && !words.isEmpty()) {
                    String command = words.get(0);
                    status.setText("आपने कहा:\n" + command);
                    runCommand(command);
                }
            }

            @Override public void onReadyForSpeech(Bundle p) {}
            @Override public void onBeginningOfSpeech() {}
            @Override public void onRmsChanged(float r) {}
            @Override public void onBufferReceived(byte[] b) {}
            @Override public void onEndOfSpeech() {}
            @Override public void onError(int e) {
                status.setText("फिर से बोलिए");
            }
            @Override public void onPartialResults(Bundle p) {}
            @Override public void onEvent(int a, Bundle b) {}
        });
    }

    void listen() {
        Intent intent = new Intent(
            RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        intent.putExtra(
            RecognizerIntent.EXTRA_LANGUAGE_MODEL,
            RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
        intent.putExtra(
            RecognizerIntent.EXTRA_LANGUAGE, "hi-IN");

        recognizer.startListening(intent);
        status.setText("सुन रहा हूं...");
    }

    void runCommand(String command) {
        if (command.contains("यूट्यूब")) {
            Intent i = getPackageManager()
                .getLaunchIntentForPackage(
                    "com.google.android.youtube");
            if (i != null) startActivity(i);
        } else if (command.contains("सेटिंग")) {
            startActivity(new Intent(
                android.provider.Settings.ACTION_SETTINGS));
        } else {
            status.setText("कमांड समझ गया:\n" + command);
        }
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if (recognizer != null) recognizer.destroy();
    }
}
