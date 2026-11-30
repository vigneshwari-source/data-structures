POWER TRACK - Updated integrated project
=========================================

New features:
1. Residential Address field when adding/updating a consumer.
2. Residential address shown in the consumer records table and Select Consumer result.
3. Filter records by All Consumers, 200 Units or Less, and Greater Than 200 Units.
4. Existing BST-based C backend, file storage, dashboard, sorting and analysis remain.

Run on Windows with MinGW GCC:
1. Open the POWER_TRACK_Address_Filter_Updated folder in VS Code.
2. Open Terminal > New Terminal.
3. Compile:
   gcc backend/power_track_server.c -o power_track_server.exe -lws2_32
4. Run:
   .\power_track_server.exe
5. Keep the terminal open.
6. Open Microsoft Edge or Chrome and visit http://localhost:8080

DATA NOTE:
The updated backend reads the previous version's electricity.dat file and upgrades it automatically.
Older records will show "Address not provided". Edit each record to enter its residential address.
Back up electricity.dat before making changes.

Educational localhost demo only; do not expose it directly to the public internet.
