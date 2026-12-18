# madrid-air-quality-ml
Madrid air quality analysis (2001–2018): preprocessing, clustering (K-Means, DBSCAN) and AQI/CAQI prediction with SVM, Random Forest and a neural network. | Ανάλυση ποιότητας αέρα στη Μαδρίτη (2001–2018): προεπεξεργασία, ομαδοποίηση και πρόβλεψη AQI/CAQI με SVM, Random Forest και νευρωνικό δίκτυο.


# Ποιότητα Αέρα στη Μαδρίτη (2001–2018)

Ανάλυση δεδομένων ρύπανσης της ατμόσφαιρας της Μαδρίτης με μεθόδους μηχανικής μάθησης. Είναι εργασία μεταπτυχιακού.

**Συγγραφέας:** Γεώργιος Αλέξανδρος Λέκκας

---

## Βήμα 1: Επεξεργασία δεδομένων

Τα scripts εκτελούνται με τη σειρά. Κάθε script διαβάζει το αρχείο που παρήγαγε το προηγούμενο.

| Script | Περιγραφή | Input → Output |
|---|---|---|
| `b1_a1.py` | Συγχώνευση των 18 ετήσιων αρχείων, ποσοστά κενών τιμών, διάγραμμα κενών τιμών | `madrid_*.csv` → `data.csv` |
| `b1_a2.py` | Αφαίρεση ακραίων τιμών με IQR (συντελεστής 5), boxplots πριν/μετά | `data.csv` → `data_2.csv` |
| `b1_a3.py` | Ιεραρχική συμπλήρωση κενών τιμών με μέσους όρους ανά σταθμό, έτος, ημέρα και ώρα | `data_2.csv` → `data_3.csv` |
| `b1_a4.py` | Υπολογισμός δείκτη AQI και κατηγορίας CAQI | `data_3.csv` → `data_4.csv` |
| `b1_bg.py` | Συντεταγμένες σταθμών, νέα features (`ti_cat`, `hour_sin`, `hour_cos`), κανονικοποίηση, κωδικοποίηση, πίνακας συσχετίσεων | `data_4.csv` → `data_f.csv` |

## Βήμα 2: Ομαδοποίηση (Clustering)

Όλα τα scripts διαβάζουν το `data_f.csv`.

| Script | Περιγραφή |
|---|---|
| `b2_A.py` | Επιλογή μεταβλητών (ANOVA F-test, Chi²) και επιλογή του k για τον K-Means (Inertia, Calinski-Harabasz, Silhouette) |
| `b2_kmeans_01.py` | Ομαδοποίηση K-Means με k=4 και αναφορά PDF με τα χαρακτηριστικά κάθε cluster |
| `b2_knee.py` | Εύρεση του eps για τον DBSCAN με τη μέθοδο knee point (δύο τρόποι) |
| `b2_dbscan_01.py` | Ομαδοποίηση DBSCAN και αναφορά PDF με τα χαρακτηριστικά κάθε cluster |

## Βήμα 3: Πρόβλεψη

Όλα τα scripts διαβάζουν το `data_f.csv`.

**Πρόβλεψη κατηγορίας CAQI (classification)**

| Script | Περιγραφή |
|---|---|
| `b3_01.py` | Chi² test για επιλογή μεταβλητών και σύγκριση δύο μοντέλων SVM |
| `b3_a1.py` | Επιλογή παραμέτρων SVM (C, kernel, gamma) με 4-fold cross-validation → `svmStats.csv` |
| `b3_a2.py` | Επιλογή παραμέτρων Random Forest (n_estimators, max_depth, max_features) με 4-fold cross-validation → `rfStats.csv` |
| `b3_sygk.py` | Σύγκριση SVM και Random Forest: classification report, confusion matrix, ROC curves |

**Πρόβλεψη τιμής AQI (regression)**

| Script | Περιγραφή |
|---|---|
| `b3_b1.py` | Επιλογή παραμέτρων νευρωνικού δικτύου (units, activation, learning rate, batch size) με 4-fold cross-validation → `b3_b1.csv` |
| `b3_b2.py` | Εκπαίδευση του τελικού νευρωνικού με early stopping, μετρικές (MAE, MSE, RMSE, MAPE) και γραφήματα σφαλμάτων |

## Storytelling

| Script | Περιγραφή |
|---|---|
| `story_1.py` | Μέσο AQI ανά σταθμό και έτος, μηνιαία πορεία του AQI με κινητό μέσο 12 μηνών (input: `data_4.csv`) |

---

## Δεδομένα

Τα δεδομένα δεν περιλαμβάνονται στο repository λόγω μεγέθους. Χρειάζονται:

- τα 18 ετήσια αρχεία `madrid_2001.csv` … `madrid_2018.csv`,
- το αρχείο `stations.csv`.

Τα αρχεία αυτά προέρχονται από το dataset *Air Quality in Madrid (2001–2018)* στο Kaggle. Για να τρέξουν τα scripts, τα CSV πρέπει να βρίσκονται στον ίδιο φάκελο με αυτά.

## Βιβλιοθήκες

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `missingno`, `kneed`, `tensorflow`

```bash
pip install pandas numpy matplotlib seaborn scikit-learn missingno kneed tensorflow
```
