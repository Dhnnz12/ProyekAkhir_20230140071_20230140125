# Dokumentasi Model

Folder ini mendokumentasikan model klasifikasi multikelas (14 kelas target `category`) yang dilatih pada `895.995` data latih dan diuji pada `385.125` data uji berbasis waktu (`SPLIT_MODE="time"`):

- **Logistic Regression:** `family="multinomial"`, `maxIter=50`, `StandardScaler=True` -> Akurasi `0,3255`, F1 Makro `0,2490`, AUC Makro `0,8208`
- **Random Forest Classifier:** `numTrees=40`, `maxDepth=14`, `maxBins=64`, `seed=42` -> Akurasi `0,3944`, F1 Makro `0,3335`, AUC Makro `0,8731`
- **Decision Tree Classifier (Terbaik F1 Makro):** `maxDepth=12`, `maxBins=64`, `minInstancesPerNode=1`, `seed=42` -> Akurasi `0,3981`, F1 Makro `0,3526`, AUC Makro `0,8676`

Artefak Spark ML Pipeline (`model_terbaik_final/`) dihasilkan otomatis saat menjalankan Bagian 11 di Google Colab.
