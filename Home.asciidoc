package com.example.android.camera2basic;
 
import android.app.Activity;
import android.app.AlertDialog;
import android.app.Dialog;
import android.app.DialogFragment;
import android.app.Fragment;
import android.content.DialogInterface;
import android.graphics.Matrix;
import android.graphics.Matrix.ScaleToFit;
import android.graphics.Point;
import android.graphics.RectF;
import android.graphics.SurfaceTexture;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.hardware.camera2.CameraAccessException;
import android.hardware.camera2.CameraCaptureSession;
import android.hardware.camera2.CameraCaptureSession.CaptureCallback;
import android.hardware.camera2.CameraCharacteristics;
import android.hardware.camera2.CameraDevice;
import android.hardware.camera2.CameraDevice.StateCallback;
import android.hardware.camera2.CameraManager;
import android.hardware.camera2.CaptureRequest;
import android.hardware.camera2.CaptureRequest.Builder;
import android.hardware.camera2.CaptureResult;
import android.hardware.camera2.TotalCaptureResult;
import android.hardware.camera2.params.StreamConfigurationMap;
import android.media.Image;
import android.media.ImageReader;
import android.media.ImageReader.OnImageAvailableListener;
import android.os.Bundle;
import android.os.Handler;
import android.os.HandlerThread;
import android.support.annotation.NonNull;
import android.support.v13.app.FragmentCompat;
import android.support.v13.app.FragmentCompat.OnRequestPermissionsResultCallback;
import android.support.v4.content.ContextCompat;
import android.util.Log;
import android.util.Size;
import android.util.SparseIntArray;
import android.view.LayoutInflater;
import android.view.Surface;
import android.view.TextureView.SurfaceTextureListener;
import android.view.View;
import android.view.View.OnClickListener;
import android.view.ViewGroup;
import android.widget.CompoundButton;
import android.widget.CompoundButton.OnCheckedChangeListener;
import android.widget.Switch;
import android.widget.TextView;
import android.widget.Toast;
import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;
 
public class Camera extends Fragment implements SensorEventListener, OnRequestPermissionsResultCallback, OnClickListener {
    static final /* synthetic */ boolean $assertionsDisabled = (!Camera.class.desiredAssertionStatus() ? true : $assertionsDisabled);
    private static final String FRAGMENT_DIALOG = "dialog";
    private static final int MAX_PREVIEW_HEIGHT = 1080;
    private static final int MAX_PREVIEW_WIDTH = 1920;
    private static final SparseIntArray ORIENTATIONS = new SparseIntArray();
    private static final int REQUEST_CAMERA_PERMISSION = 1;
    private static final int STATE_PICTURE_TAKEN = 4;
    private static final int STATE_PREVIEW = 0;
    private static final int STATE_WAITING_LOCK = 1;
    private static final int STATE_WAITING_NON_PRECAPTURE = 3;
    private static final int STATE_WAITING_PRECAPTURE = 2;
    private static final String TAG = "Camera";
    private static boolean gyroscopeIsActive = $assertionsDisabled;
    private static TextView label_force;
    private static TextView label_x;
    private static TextView label_y;
    private static TextView label_z;
    private static Sensor mAccelerometerSensor;
    private static Sensor mMagneticFieldSensor;
    public static SensorManager mSensorManager;
    private static Switch switch_gyroscope;
    private Handler mBackgroundHandler;
    private HandlerThread mBackgroundThread;
    private CameraDevice mCameraDevice;
    private String mCameraId;
    private Semaphore mCameraOpenCloseLock = new Semaphore(STATE_WAITING_LOCK);
    private CaptureCallback mCaptureCallback = new CaptureCallback() {
        private void process(CaptureResult result) {
            Integer aeState;
            switch (Camera.this.mState) {
                case Camera.STATE_WAITING_LOCK /*1*/:
                    Integer afState = (Integer) result.get(CaptureResult.CONTROL_AF_STATE);
                    if (afState == null) {
                        Camera.this.captureStillPicture();
                        return;
                    } else if (Camera.STATE_PICTURE_TAKEN == afState.intValue() || 5 == afState.intValue()) {
                        aeState = (Integer) result.get(CaptureResult.CONTROL_AE_STATE);
                        if (aeState == null || aeState.intValue() == Camera.STATE_WAITING_PRECAPTURE) {
                            Camera.this.mState = Camera.STATE_PICTURE_TAKEN;
                            Camera.this.captureStillPicture();
                            return;
                        }
                        Camera.this.runPrecaptureSequence();
                        return;
                    } else {
                        return;
                    }
                case Camera.STATE_WAITING_PRECAPTURE /*2*/:
                    aeState = (Integer) result.get(CaptureResult.CONTROL_AE_STATE);
                    if (aeState == null || aeState.intValue() == 5 || aeState.intValue() == Camera.STATE_PICTURE_TAKEN) {
                        Camera.this.mState = Camera.STATE_WAITING_NON_PRECAPTURE;
                        return;
                    }
                    return;
                case Camera.STATE_WAITING_NON_PRECAPTURE /*3*/:
                    aeState = (Integer) result.get(CaptureResult.CONTROL_AE_STATE);
                    if (aeState == null || aeState.intValue() != 5) {
                        Camera.this.mState = Camera.STATE_PICTURE_TAKEN;
                        Camera.this.captureStillPicture();
                        return;
                    }
                    return;
                default:
                    return;
            }
        }
 
        public void onCaptureProgressed(@NonNull CameraCaptureSession session, @NonNull CaptureRequest request, @NonNull CaptureResult partialResult) {
            process(partialResult);
        }
 
        public void onCaptureCompleted(@NonNull CameraCaptureSession session, @NonNull CaptureRequest request, @NonNull TotalCaptureResult result) {
            process(result);
        }
    };
    private CameraCaptureSession mCaptureSession;
    private File mFile;
    private boolean mFlashSupported = $assertionsDisabled;
    private ImageReader mImageReader;
    private final OnImageAvailableListener mOnImageAvailableListener = new OnImageAvailableListener() {
        public void onImageAvailable(ImageReader reader) {
            Camera camera = Camera.this;
            File externalFilesDir = Camera.this.getActivity().getExternalFilesDir(null);
            Object[] objArr = new Object[Camera.STATE_WAITING_LOCK];
            objArr[Camera.STATE_PREVIEW] = Long.valueOf(System.currentTimeMillis());
            camera.mFile = new File(externalFilesDir, String.format("%d.jpg", objArr));
            Camera.this.mBackgroundHandler.post(new ImageSaver(reader.acquireNextImage(), Camera.this.mFile));
        }
    };
    private CaptureRequest mPreviewRequest;
    private Builder mPreviewRequestBuilder;
    private Size mPreviewSize;
    private int mState = STATE_PREVIEW;
    private final StateCallback mStateCallback = new StateCallback() {
        public void onOpened(@NonNull CameraDevice cameraDevice) {
            Camera.this.mCameraOpenCloseLock.release();
            Camera.this.mCameraDevice = cameraDevice;
            Camera.this.createCameraPreviewSession();
        }
 
        public void onDisconnected(@NonNull CameraDevice cameraDevice) {
            Camera.this.mCameraOpenCloseLock.release();
            cameraDevice.close();
            Camera.this.mCameraDevice = null;
        }
 
        public void onError(@NonNull CameraDevice cameraDevice, int error) {
            Camera.this.mCameraOpenCloseLock.release();
            cameraDevice.close();
            Camera.this.mCameraDevice = null;
            Activity activity = Camera.this.getActivity();
            if (activity != null) {
                activity.finish();
            }
        }
    };
    private final SurfaceTextureListener mSurfaceTextureListener = new SurfaceTextureListener() {
        public void onSurfaceTextureAvailable(SurfaceTexture texture, int width, int height) {
            Camera.this.openCamera(width, height);
        }
 
        public void onSurfaceTextureSizeChanged(SurfaceTexture texture, int width, int height) {
            Camera.this.configureTransform(width, height);
        }
 
        public boolean onSurfaceTextureDestroyed(SurfaceTexture texture) {
            return true;
        }
 
        public void onSurfaceTextureUpdated(SurfaceTexture texture) {
        }
    };
    private AutoFitTextureView mTextureView;
 
    static class CompareSizesByArea implements Comparator<Size> {
        CompareSizesByArea() {
        }
 
        public int compare(Size lhs, Size rhs) {
            return Long.signum((((long) lhs.getWidth()) * ((long) lhs.getHeight())) - (((long) rhs.getWidth()) * ((long) rhs.getHeight())));
        }
    }
 
    public static class ConfirmationDialog extends DialogFragment {
        public Dialog onCreateDialog(Bundle savedInstanceState) {
            final Fragment parent = getParentFragment();
            return new AlertDialog.Builder(getActivity()).setMessage(R.string.request_permission).setPositiveButton(17039370, new DialogInterface.OnClickListener() {
                public void onClick(DialogInterface dialog, int which) {
                    Fragment fragment = parent;
                    String[] strArr = new String[Camera.STATE_WAITING_LOCK];
                    strArr[Camera.STATE_PREVIEW] = "android.permission.CAMERA";
                    FragmentCompat.requestPermissions(fragment, strArr, Camera.STATE_WAITING_LOCK);
                }
            }).setNegativeButton(17039360, new DialogInterface.OnClickListener() {
                public void onClick(DialogInterface dialog, int which) {
                    Activity activity = parent.getActivity();
                    if (activity != null) {
                        activity.finish();
                    }
                }
            }).create();
        }
    }
 
    public static class ErrorDialog extends DialogFragment {
        private static final String ARG_MESSAGE = "message";
 
        public static ErrorDialog newInstance(String message) {
            ErrorDialog dialog = new ErrorDialog();
            Bundle args = new Bundle();
            args.putString(ARG_MESSAGE, message);
            dialog.setArguments(args);
            return dialog;
        }
 
        public Dialog onCreateDialog(Bundle savedInstanceState) {
            final Activity activity = getActivity();
            return new AlertDialog.Builder(activity).setMessage(getArguments().getString(ARG_MESSAGE)).setPositiveButton(17039370, new DialogInterface.OnClickListener() {
                public void onClick(DialogInterface dialogInterface, int i) {
                    activity.finish();
                }
            }).create();
        }
    }
 
    private static class ImageSaver implements Runnable {
        private final File mFile;
        private final Image mImage;
 
        public ImageSaver(Image image, File file) {
            this.mImage = image;
            this.mFile = file;
        }
 
        public void run() {
            IOException e;
            Throwable th;
            ByteBuffer buffer = this.mImage.getPlanes()[Camera.STATE_PREVIEW].getBuffer();
            byte[] bytes = new byte[buffer.remaining()];
            buffer.get(bytes);
            FileOutputStream output = null;
            try {
                FileOutputStream output2 = new FileOutputStream(this.mFile);
                try {
                    output2.write(bytes);
                    this.mImage.close();
                    if (output2 != null) {
                        try {
                            output2.close();
                            output = output2;
                            return;
                        } catch (IOException e2) {
                            e2.printStackTrace();
                            output = output2;
                            return;
                        }
                    }
                } catch (IOException e3) {
                    e2 = e3;
                    output = output2;
                    try {
                        e2.printStackTrace();
                        this.mImage.close();
                        if (output != null) {
                            try {
                                output.close();
                            } catch (IOException e22) {
                                e22.printStackTrace();
                            }
                        }
                    } catch (Throwable th2) {
                        th = th2;
                        this.mImage.close();
                        if (output != null) {
                            try {
                                output.close();
                            } catch (IOException e222) {
                                e222.printStackTrace();
                            }
                        }
                        throw th;
                    }
                } catch (Throwable th3) {
                    th = th3;
                    output = output2;
                    this.mImage.close();
                    if (output != null) {
                        output.close();
                    }
                    throw th;
                }
            } catch (IOException e4) {
                e222 = e4;
                e222.printStackTrace();
                this.mImage.close();
                if (output != null) {
                    output.close();
                }
            }
        }
    }
 
    static {
        ORIENTATIONS.append(STATE_PREVIEW, 90);
        ORIENTATIONS.append(STATE_WAITING_LOCK, STATE_PREVIEW);
        ORIENTATIONS.append(STATE_WAITING_PRECAPTURE, 270);
        ORIENTATIONS.append(STATE_WAITING_NON_PRECAPTURE, 180);
    }
 
    private void showToast(final String text) {
        final Activity activity = getActivity();
        if (activity != null) {
            activity.runOnUiThread(new Runnable() {
                public void run() {
                    Toast.makeText(activity, text, Camera.STATE_PREVIEW).show();
                }
            });
        }
    }
 
    private static Size chooseOptimalSize(Size[] choices, int textureViewWidth, int textureViewHeight, int maxWidth, int maxHeight, Size aspectRatio) {
        List<Size> bigEnough = new ArrayList();
        List<Size> notBigEnough = new ArrayList();
        int w = aspectRatio.getWidth();
        int h = aspectRatio.getHeight();
        Size[] arr$ = choices;
        int len$ = arr$.length;
        for (int i$ = STATE_PREVIEW; i$ < len$; i$ += STATE_WAITING_LOCK) {
            Size option = arr$[i$];
            if (option.getWidth() <= maxWidth && option.getHeight() <= maxHeight && option.getHeight() == (option.getWidth() * h) / w) {
                if (option.getWidth() < textureViewWidth || option.getHeight() < textureViewHeight) {
                    notBigEnough.add(option);
                } else {
                    bigEnough.add(option);
                }
            }
        }
        if (bigEnough.size() > 0) {
            return (Size) Collections.min(bigEnough, new CompareSizesByArea());
        }
        if (notBigEnough.size() > 0) {
            return (Size) Collections.max(notBigEnough, new CompareSizesByArea());
        }
        Log.e(TAG, "Couldn't find any suitable preview size");
        return choices[STATE_PREVIEW];
    }
 
    public static Camera newInstance() {
        return new Camera();
    }
 
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_camera2_basic, container, $assertionsDisabled);
    }
 
    public void onViewCreated(View view, Bundle savedInstanceState) {
        view.findViewById(R.id.picture).setOnClickListener(this);
        this.mTextureView = (AutoFitTextureView) view.findViewById(R.id.texture);
        mSensorManager = (SensorManager) getActivity().getSystemService("sensor");
        List<Sensor> sensors = mSensorManager.getSensorList(-1);
        if (sensors.size() > 0) {
            for (Sensor sensor : sensors) {
                switch (sensor.getType()) {
                    case STATE_WAITING_LOCK /*1*/:
                        if (mAccelerometerSensor != null) {
                            break;
                        }
                        mAccelerometerSensor = sensor;
                        break;
                    default:
                        break;
                }
            }
        }
        label_x = (TextView) view.findViewById(R.id.label_x);
        label_y = (TextView) view.findViewById(R.id.label_y);
        label_z = (TextView) view.findViewById(R.id.label_z);
        label_force = (TextView) view.findViewById(R.id.label_force);
        switch_gyroscope = (Switch) view.findViewById(R.id.switch_gyroscope);
        Camera context = this;
        switch_gyroscope.setOnCheckedChangeListener(new OnCheckedChangeListener() {
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (isChecked) {
                    Camera.gyroscopeIsActive = true;
                    Camera.label_x.setVisibility(Camera.STATE_PREVIEW);
                    Camera.label_y.setVisibility(Camera.STATE_PREVIEW);
                    Camera.label_z.setVisibility(Camera.STATE_PREVIEW);
                    Camera.label_force.setVisibility(Camera.STATE_PREVIEW);
                } else {
                    Camera.gyroscopeIsActive = Camera.$assertionsDisabled;
                    Camera.label_x.setVisibility(Camera.STATE_PICTURE_TAKEN);
                    Camera.label_y.setVisibility(Camera.STATE_PICTURE_TAKEN);
                    Camera.label_z.setVisibility(Camera.STATE_PICTURE_TAKEN);
                    Camera.label_force.setVisibility(Camera.STATE_PICTURE_TAKEN);
                }
                Log.d("Application", "gyroscopeIsActive " + String.valueOf(Camera.gyroscopeIsActive));
            }
        });
    }
 
    public void onSensorChanged(SensorEvent event) {
        float[] values = event.values;
        switch (event.sensor.getType()) {
            case STATE_WAITING_LOCK /*1*/:
                TextView textView = label_x;
                StringBuilder append = new StringBuilder().append("X: ");
                Object[] objArr = new Object[STATE_WAITING_LOCK];
                objArr[STATE_PREVIEW] = Float.valueOf(event.values[STATE_PREVIEW]);
                textView.setText(append.append(String.format("%1.3f", objArr)).toString());
                textView = label_y;
                append = new StringBuilder().append("Y: ");
                objArr = new Object[STATE_WAITING_LOCK];
                objArr[STATE_PREVIEW] = Float.valueOf(event.values[STATE_WAITING_LOCK]);
                textView.setText(append.append(String.format("%1.3f", objArr)).toString());
                textView = label_z;
                append = new StringBuilder().append("Z: ");
                objArr = new Object[STATE_WAITING_LOCK];
                objArr[STATE_PREVIEW] = Float.valueOf(event.values[STATE_WAITING_PRECAPTURE]);
                textView.setText(append.append(String.format("%1.3f", objArr)).toString());
                return;
            default:
                return;
        }
    }
 
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
    }
 
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        File externalFilesDir = getActivity().getExternalFilesDir(null);
        Object[] objArr = new Object[STATE_WAITING_LOCK];
        objArr[STATE_PREVIEW] = Long.valueOf(System.currentTimeMillis());
        this.mFile = new File(externalFilesDir, String.format("%d.jpg", objArr));
    }
 
    public void onResume() {
        super.onResume();
        startBackgroundThread();
        mSensorManager.registerListener(this, mAccelerometerSensor, STATE_WAITING_LOCK);
        mSensorManager.registerListener(this, mMagneticFieldSensor, STATE_WAITING_LOCK);
        if (this.mTextureView.isAvailable()) {
            openCamera(this.mTextureView.getWidth(), this.mTextureView.getHeight());
        } else {
            this.mTextureView.setSurfaceTextureListener(this.mSurfaceTextureListener);
        }
    }
 
    public void onPause() {
        closeCamera();
        stopBackgroundThread();
        super.onPause();
        mSensorManager.unregisterListener(this);
    }
 
    private void requestCameraPermission() {
        if (FragmentCompat.shouldShowRequestPermissionRationale(this, "android.permission.CAMERA")) {
            new ConfirmationDialog().show(getChildFragmentManager(), FRAGMENT_DIALOG);
            return;
        }
        String[] strArr = new String[STATE_WAITING_LOCK];
        strArr[STATE_PREVIEW] = "android.permission.CAMERA";
        FragmentCompat.requestPermissions(this, strArr, STATE_WAITING_LOCK);
    }
 
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        if (requestCode != STATE_WAITING_LOCK) {
            super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        } else if (grantResults.length != STATE_WAITING_LOCK || grantResults[STATE_PREVIEW] != 0) {
            ErrorDialog.newInstance(getString(R.string.request_permission)).show(getChildFragmentManager(), FRAGMENT_DIALOG);
        }
    }
 
    private void setUpCameraOutputs(int width, int height) {
        Activity activity = getActivity();
        CameraManager manager = (CameraManager) activity.getSystemService("camera");
        try {
            String[] arr$ = manager.getCameraIdList();
            int len$ = arr$.length;
            for (int i$ = STATE_PREVIEW; i$ < len$; i$ += STATE_WAITING_LOCK) {
                String cameraId = arr$[i$];
                CameraCharacteristics characteristics = manager.getCameraCharacteristics(cameraId);
                Integer facing = (Integer) characteristics.get(CameraCharacteristics.LENS_FACING);
                if (facing == null || facing.intValue() != 0) {
                    StreamConfigurationMap map = (StreamConfigurationMap) characteristics.get(CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP);
                    if (map != null) {
                        Size largest = (Size) Collections.max(Arrays.asList(map.getOutputSizes(256)), new CompareSizesByArea());
                        this.mImageReader = ImageReader.newInstance(largest.getWidth(), largest.getHeight(), 256, STATE_WAITING_PRECAPTURE);
                        this.mImageReader.setOnImageAvailableListener(this.mOnImageAvailableListener, this.mBackgroundHandler);
                        int displayRotation = activity.getWindowManager().getDefaultDisplay().getRotation();
                        int sensorOrientation = ((Integer) characteristics.get(CameraCharacteristics.SENSOR_ORIENTATION)).intValue();
                        boolean swappedDimensions = $assertionsDisabled;
                        switch (displayRotation) {
                            case STATE_PREVIEW /*0*/:
                            case STATE_WAITING_PRECAPTURE /*2*/:
                                if (sensorOrientation == 90 || sensorOrientation == 270) {
                                    swappedDimensions = true;
                                    break;
                                }
                            case STATE_WAITING_LOCK /*1*/:
                            case STATE_WAITING_NON_PRECAPTURE /*3*/:
                                if (sensorOrientation == 0 || sensorOrientation == 180) {
                                    swappedDimensions = true;
                                    break;
                                }
                            default:
                                Log.e(TAG, "Display rotation is invalid: " + displayRotation);
                                break;
                        }
                        Point displaySize = new Point();
                        activity.getWindowManager().getDefaultDisplay().getSize(displaySize);
                        int rotatedPreviewWidth = width;
                        int rotatedPreviewHeight = height;
                        int maxPreviewWidth = displaySize.x;
                        int maxPreviewHeight = displaySize.y;
                        if (swappedDimensions) {
                            rotatedPreviewWidth = height;
                            rotatedPreviewHeight = width;
                            maxPreviewWidth = displaySize.y;
                            maxPreviewHeight = displaySize.x;
                        }
                        if (maxPreviewWidth > MAX_PREVIEW_WIDTH) {
                            maxPreviewWidth = MAX_PREVIEW_WIDTH;
                        }
                        if (maxPreviewHeight > MAX_PREVIEW_HEIGHT) {
                            maxPreviewHeight = MAX_PREVIEW_HEIGHT;
                        }
                        this.mPreviewSize = chooseOptimalSize(map.getOutputSizes(SurfaceTexture.class), rotatedPreviewWidth, rotatedPreviewHeight, maxPreviewWidth, maxPreviewHeight, largest);
                        if (getResources().getConfiguration().orientation == STATE_WAITING_PRECAPTURE) {
                            this.mTextureView.setAspectRatio(this.mPreviewSize.getWidth(), this.mPreviewSize.getHeight());
                        } else {
                            this.mTextureView.setAspectRatio(this.mPreviewSize.getHeight(), this.mPreviewSize.getWidth());
                        }
                        Boolean available = (Boolean) characteristics.get(CameraCharacteristics.FLASH_INFO_AVAILABLE);
                        this.mCameraId = cameraId;
                        return;
                    }
                }
            }
        } catch (CameraAccessException e) {
            e.printStackTrace();
        } catch (NullPointerException e2) {
            ErrorDialog.newInstance(getString(R.string.camera_error)).show(getChildFragmentManager(), FRAGMENT_DIALOG);
        }
    }
 
    private void openCamera(int width, int height) {
        if (ContextCompat.checkSelfPermission(getActivity(), "android.permission.CAMERA") != 0) {
            requestCameraPermission();
            return;
        }
        setUpCameraOutputs(width, height);
        configureTransform(width, height);
        CameraManager manager = (CameraManager) getActivity().getSystemService("camera");
        try {
            if (this.mCameraOpenCloseLock.tryAcquire(2500, TimeUnit.MILLISECONDS)) {
                manager.openCamera(this.mCameraId, this.mStateCallback, this.mBackgroundHandler);
                return;
            }
            throw new RuntimeException("Time out waiting to lock camera opening.");
        } catch (CameraAccessException e) {
            e.printStackTrace();
        } catch (InterruptedException e2) {
            throw new RuntimeException("Interrupted while trying to lock camera opening.", e2);
        }
    }
 
    private void closeCamera() {
        try {
            this.mCameraOpenCloseLock.acquire();
            if (this.mCaptureSession != null) {
                this.mCaptureSession.close();
                this.mCaptureSession = null;
            }
            if (this.mCameraDevice != null) {
                this.mCameraDevice.close();
                this.mCameraDevice = null;
            }
            if (this.mImageReader != null) {
                this.mImageReader.close();
                this.mImageReader = null;
            }
            this.mCameraOpenCloseLock.release();
        } catch (InterruptedException e) {
            throw new RuntimeException("Interrupted while trying to lock camera closing.", e);
        } catch (Throwable th) {
            this.mCameraOpenCloseLock.release();
        }
    }
 
    private void startBackgroundThread() {
        this.mBackgroundThread = new HandlerThread("CameraBackground");
        this.mBackgroundThread.start();
        this.mBackgroundHandler = new Handler(this.mBackgroundThread.getLooper());
    }
 
    private void stopBackgroundThread() {
        this.mBackgroundThread.quitSafely();
        try {
            this.mBackgroundThread.join();
            this.mBackgroundThread = null;
            this.mBackgroundHandler = null;
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
 
    private void createCameraPreviewSession() {
        try {
            SurfaceTexture texture = this.mTextureView.getSurfaceTexture();
            if ($assertionsDisabled || texture != null) {
                texture.setDefaultBufferSize(this.mPreviewSize.getWidth(), this.mPreviewSize.getHeight());
                Surface surface = new Surface(texture);
                this.mPreviewRequestBuilder = this.mCameraDevice.createCaptureRequest(STATE_WAITING_LOCK);
                this.mPreviewRequestBuilder.addTarget(surface);
                CameraDevice cameraDevice = this.mCameraDevice;
                Surface[] surfaceArr = new Surface[STATE_WAITING_PRECAPTURE];
                surfaceArr[STATE_PREVIEW] = surface;
                surfaceArr[STATE_WAITING_LOCK] = this.mImageReader.getSurface();
                cameraDevice.createCaptureSession(Arrays.asList(surfaceArr), new CameraCaptureSession.StateCallback() {
                    public void onConfigured(@NonNull CameraCaptureSession cameraCaptureSession) {
                        if (Camera.this.mCameraDevice != null) {
                            Camera.this.mCaptureSession = cameraCaptureSession;
                            try {
                                Camera.this.mPreviewRequestBuilder.set(CaptureRequest.CONTROL_AF_MODE, Integer.valueOf(Camera.STATE_PICTURE_TAKEN));
                                Camera.this.mPreviewRequest = Camera.this.mPreviewRequestBuilder.build();
                                Camera.this.mCaptureSession.setRepeatingRequest(Camera.this.mPreviewRequest, Camera.this.mCaptureCallback, Camera.this.mBackgroundHandler);
                            } catch (CameraAccessException e) {
                                e.printStackTrace();
                            }
                        }
                    }
 
                    public void onConfigureFailed(@NonNull CameraCaptureSession cameraCaptureSession) {
                        Camera.this.showToast("Failed");
                    }
                }, null);
                return;
            }
            throw new AssertionError();
        } catch (CameraAccessException e) {
            e.printStackTrace();
        }
    }
 
    private void configureTransform(int viewWidth, int viewHeight) {
        Activity activity = getActivity();
        if (this.mTextureView != null && this.mPreviewSize != null && activity != null) {
            int rotation = activity.getWindowManager().getDefaultDisplay().getRotation();
            Matrix matrix = new Matrix();
            RectF viewRect = new RectF(0.0f, 0.0f, (float) viewWidth, (float) viewHeight);
            RectF bufferRect = new RectF(0.0f, 0.0f, (float) this.mPreviewSize.getHeight(), (float) this.mPreviewSize.getWidth());
            float centerX = viewRect.centerX();
            float centerY = viewRect.centerY();
            if (STATE_WAITING_LOCK == rotation || STATE_WAITING_NON_PRECAPTURE == rotation) {
                bufferRect.offset(centerX - bufferRect.centerX(), centerY - bufferRect.centerY());
                matrix.setRectToRect(viewRect, bufferRect, ScaleToFit.FILL);
                float scale = Math.max(((float) viewHeight) / ((float) this.mPreviewSize.getHeight()), ((float) viewWidth) / ((float) this.mPreviewSize.getWidth()));
                matrix.postScale(scale, scale, centerX, centerY);
                matrix.postRotate((float) ((rotation - 2) * 90), centerX, centerY);
            } else if (STATE_WAITING_PRECAPTURE == rotation) {
                matrix.postRotate(180.0f, centerX, centerY);
            }
            this.mTextureView.setTransform(matrix);
        }
    }
 
    private void takePicture() {
        lockFocus();
    }
 
    private void lockFocus() {
        try {
            this.mPreviewRequestBuilder.set(CaptureRequest.CONTROL_AF_TRIGGER, Integer.valueOf(STATE_WAITING_LOCK));
            this.mState = STATE_WAITING_LOCK;
            this.mCaptureSession.capture(this.mPreviewRequestBuilder.build(), this.mCaptureCallback, this.mBackgroundHandler);
        } catch (CameraAccessException e) {
            e.printStackTrace();
        }
    }
 
    private void runPrecaptureSequence() {
        try {
            this.mPreviewRequestBuilder.set(CaptureRequest.CONTROL_AE_PRECAPTURE_TRIGGER, Integer.valueOf(STATE_WAITING_LOCK));
            this.mState = STATE_WAITING_PRECAPTURE;
            this.mCaptureSession.capture(this.mPreviewRequestBuilder.build(), this.mCaptureCallback, this.mBackgroundHandler);
        } catch (CameraAccessException e) {
            e.printStackTrace();
        }
    }
 
    private void captureStillPicture() {
        try {
            Activity activity = getActivity();
            if (activity != null && this.mCameraDevice != null) {
                Builder captureBuilder = this.mCameraDevice.createCaptureRequest(STATE_WAITING_PRECAPTURE);
                captureBuilder.addTarget(this.mImageReader.getSurface());
                captureBuilder.set(CaptureRequest.JPEG_ORIENTATION, Integer.valueOf(ORIENTATIONS.get(activity.getWindowManager().getDefaultDisplay().getRotation())));
                CaptureCallback CaptureCallback = new CaptureCallback() {
                    public void onCaptureCompleted(@NonNull CameraCaptureSession session, @NonNull CaptureRequest request, @NonNull TotalCaptureResult result) {
                        Camera.this.showToast("Saved: " + Camera.this.mFile);
                        Log.d(Camera.TAG, Camera.this.mFile.toString());
                        Camera.this.unlockFocus();
                    }
                };
                this.mCaptureSession.stopRepeating();
                this.mCaptureSession.capture(captureBuilder.build(), CaptureCallback, null);
            }
        } catch (CameraAccessException e) {
            e.printStackTrace();
        }
    }
 
    private void unlockFocus() {
        try {
            this.mPreviewRequestBuilder.set(CaptureRequest.CONTROL_AF_TRIGGER, Integer.valueOf(STATE_WAITING_PRECAPTURE));
            this.mCaptureSession.capture(this.mPreviewRequestBuilder.build(), this.mCaptureCallback, this.mBackgroundHandler);
            this.mState = STATE_PREVIEW;
            this.mCaptureSession.setRepeatingRequest(this.mPreviewRequest, this.mCaptureCallback, this.mBackgroundHandler);
        } catch (CameraAccessException e) {
            e.printStackTrace();
        }
    }
 
    public void onClick(View view) {
        switch (view.getId()) {
            case R.id.picture /*2131427408*/:
                takePicture();
                return;
            default:
                return;
        }
    }
}