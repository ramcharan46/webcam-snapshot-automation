# Webcam Snapshot Automation — PRO-C102

Two Python exercises for taking a webcam snapshot with OpenCV. [code.py](code.py) captures a frame from the default camera and saves it as `newpic1.jpg`. [abc.py](abc.py) is a separate experiment that saves PNGs and sends them to Dropbox.

## Take a local snapshot

Use Python 3 with an available webcam. Run from the repository root in a virtual environment.

```sh
python -m pip install opencv-python
python code.py
```

Look for `newpic1.jpg` in the current directory. If it does not appear, check camera permissions, close other applications using the webcam, and confirm that the intended device is camera index 0.

## Dropbox experiment status

Before running [abc.py](abc.py), replace its hard-coded credential with a token supplied through local configuration and revoke the credential previously committed to Git. The current script also needs a timing fix: after the initial delay it can take and upload snapshots repeatedly without waiting between captures. The local snapshot script works independently of Dropbox.
