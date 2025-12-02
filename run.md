@echo off
echo Starting Image Tampering Detection Application...

echo Starting Backend Server...
start cmd /k "cd image-tampering-backend; python app.py"

timeout /t 5 /nobreak > nul

echo Starting Frontend Server...
start cmd /k "cd image-tampered-Frontend ; npm run dev"

echo Both servers are starting...
echo Backend will be available at: http://localhost:5000
echo Frontend will be available at: http://localhost:5173
pause
