# AI Lab Finals Merged

---

## Paper 1: Final Exam — Spring 2026

**National University of Computer and Emerging Sciences — Lahore Campus**  
**Department of Computer Science**  
**Artificial Intelligence Lab (AL2002)**

| Field | Details |
| :--- | :--- |
| Date | May 25th, 2026 |
| Course Instructor(s) | Rida Amir, M Hassan, Sohaib Ahmad, Jawad Khan, Sadia Shafique, Kanz ul eeman, Raja Ijaz, Hira Tayyab, Isbah Malik, Hassan Akbar |
| Total Time (Hrs) | 2hrs |
| Total Marks | 50 |
| Total Questions | 3 |

Attempt all THREE questions. Drag and Drop the file into your respective submission folder. The folder will close automatically on time, hence submission on time, submission of correct `.ipynb` file with your rollNo is your responsibility. If you fail to do so, you will be awarded with zero marks.

- **Submission Path:** `\\exam\Exam\Final Exam\Artificial Intelligence\Submissions\Your Section`
- **Dataset Path:** `\\exam\Exam\Final Exam\Artificial Intelligence\Paper`

### Q1: Data Cleaning (FOR ALL SECTIONS) [18 marks]
This dataset contains survey-based information about students' social media usage habits and levels of addiction. Each record represents an individual student's response, providing a detailed view of how social media use varies across different student groups.

a) Load the given dataset. **(1)**  
b) Display the first 5 rows of the dataset. **(1)**  
c) Drop `Student_ID` column. **(2)**  
d) Display the missing value counts per column. **(1)**  
e) Identify and fill missing values in all columns using appropriate techniques. **(4)**  
f) Remove duplicate data from all rows. **(1)**  
g) Convert categorical columns into numerical codes using appropriate feature encoding techniques. **(4)**  
h) Split the dataset into 30% test and 70% training set using the code below: **(1)**
```python
X_train, X_test = train_test_split(df, test_size=TEST_PERCENTAGE, random_state=42)
```
i) Assign a variable `n_features`, the numbers of columns in the cleaned dataset. **(1)**  
j) Normalize the entire dataset between 0-1. **(2)**

### Q2: Model Training (FOR BCS AND BSE SECTIONS ONLY) [21 marks]

#### Part A [8 marks]
a) Apply `KMeans` from `sklearn.cluster` to cluster `X_train` into 3 clusters. Display your cluster centers. **(2+1)**  
b) Re-run `KMeans` for values of $k$ ranging for 1-10 and store `.inertia_` for each run. **(2)**  
c) Plot an elbow curve using inertia at y axis and $k$ at x-axis. **(2)**  
d) Based on your elbow curve, what is the optimal value of $k$? **(1)**

#### Part B [13 marks]
An autoencoder is a neural network used for learning compressed representations of data. They can compress tabular datasets by reducing the number of features into a smaller latent representation and then reconstructing the original input. It consists of two parts:
- **Encoder:** compresses the input into a smaller representation
- **Decoder:** reconstructs the original input from the compressed representation

e) Build a neural network with encoder-decoder architecture (referred as autoencoder) using tensorflow/keras with the following layers: **(7)**
   a. Input Layer with number of neurons equal to `n_features` from Q1(i)
   b. Encoder:
      i. Dense layer with 64 neurons and `'relu'` activation
      ii. Dense layer with 32 neurons and `'relu'` activation
      iii. Bottleneck layer: Dense with 16 neurons and `'relu'` activation
   c. Decoder:
      i. Dense layer with 32 neurons and `'relu'` activation
      ii. Dense layer with 64 neurons and `'relu'` activation
      iii. Output layer with `n_features` neurons and `'sigmoid'` activation  
f) Compile the model with: `optimizer='adam'`, `loss='mse'` **(2)**  
g) Train the model using your cleaned dataset from Q1 with early stopping and the following parameters: `epochs=20`, `batch_size=32`, `validation_split=0.2` **(2+2)**  
*Note: Since this is an autoencoder, the target labels ($y$) will be the same as the input data ($X$).*

### Q2: Model Training (FOR BDS SECTIONS ONLY) [21 marks]
An autoencoder is a neural network used for learning compressed representations of data. They can compress tabular datasets by reducing the number of features into a smaller latent representation and then reconstructing the original input. It consists of two parts:
- **Encoder:** compresses the input into a smaller representation
- **Decoder:** reconstructs the original input from the compressed representation

a) Convert `X_train` and `X_test` to tensors **(1)**  
b) Split `X_train` into 80% train and 20% validation set using the code provided in Q1(h) **(1)**  
c) Build a neural network with encoder-decoder architecture (referred as autoencoder) using pytorch with the following layers: **(10)**
   a. Input Layer with number of neurons equal to `n_features` from Q1(i)
   b. Encoder:
      i. Linear layer with 64 neurons, ReLU activation and 20% dropout
      ii. Linear layer with 32 neurons, ReLU activation and 10% dropout
      iii. Bottleneck layer: Linear with 16 neurons and ReLU activation
   c. Decoder:
      i. Linear layer with 32 neurons, ReLU activation and 10% dropout
      ii. Linear layer with 64 neurons, ReLU activation and 20% dropout
      iii. Output layer with `n_features` neurons and Sigmoid activation  
d) Compile the model with: **(2)**
```python
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.01)
```
e) Train the model using your cleaned dataset from Q1 with early stopping and 50 epochs. **(4+3)**  
*Note: Since this is an autoencoder, the target labels ($y$) will be the same as the input data ($X$).*

### Q3: Model Evaluation (FOR ALL SECTIONS) [11 marks]
a) Plot the loss curve for your autoencoder from Q2 and analyze model behavior to answer the following question: Is the model underfitting, overfitting or well-fitted? **(4+1)**  
b) Evaluate the performance of your autoencoder from Q2 using the code given below: **(2)**
```python
from sklearn.metrics import mean_squared_error
# Calculate reconstruction error
mse = mean_squared_error(X_test.flatten(), reconstructed_data.flatten())
print("Reconstruction MSE:", mse)
```
where `reconstructed_data` is the output generated by the autoencoder (your neural network) for `X_test`.  
c) Complete the matplotlib code implementation given below to compare your results: **(4)**
```python
sample_index = 0
# set figure size with 4 height and 12 width
# YOUR CODE HERE
plt.plot(X_test[sample_index], label='Original', marker='o')
plt.plot(reconstructed_data[sample_index], label='Reconstructed', marker='x')
plt.title("Original vs Reconstructed Data")
# Print label for x-axis
# YOUR CODE HERE
# Print label for y-axis
# YOUR CODE HERE
# Display legend to differentiate the two plots
# YOUR CODE HERE
plt.show()
```

#### Reference Table for Libraries

| Main Library | Sub-Libraries / Classes / Functions |
| :--- | :--- |
| `sklearn.preprocessing` | `LabelEncoder`, `OrdinalEncoder`, `StandardScaler`, `MinMaxScaler` |
| `sklearn.model_selection` | `train_test_split`, `KFold`, `cross_val_score` |
| `sklearn.metrics` | `accuracy_score`, `precision_score`, `recall_score`, `f1_score`, `confusion_matrix`, `classification_report`, `mean_squared_error`, `mean_absolute_error`, `r2_score` |
| `sklearn.cluster` | `KMeans` |
| `tensorflow.keras.models` | `Sequential`, `Model` |
| `tensorflow.keras.layers` | `Dense`, `Input`, `Conv2D`, `MaxPooling2D`, `Flatten`, `Dropout` |
| `tensorflow.keras.callbacks` | `EarlyStopping`, `ModelCheckpoint`, `ReduceLROnPlateau` |
| `tensorflow.keras.optimizers` | `Adam`, `SGD`, `RMSprop` |
| `torch` | `tensor`, `from_numpy`, `cuda`, `manual_seed`, `no_grad`, `save`, `load` |
| `torch.nn` | `Module`, `Linear`, `ReLU`, `Sigmoid`, `Softmax`, `Sequential`, `MSELoss`, `CrossEntropyLoss`, `Dropout`, `BatchNorm1d` |
| `torch.optim` | `Adam`, `SGD`, `RMSprop`, `Adagrad` |
| `warnings` | `filterwarnings`, `simplefilter` |

---

## Paper 2: Final Exam — Fall 2024

*(Note: Identical to `AI_LAB_FINAL_F2024.md`)*

---

## Paper 3: Final Exam — Spring 2025

*(Note: Identical to `AI_lab_final_s2025.md`)*

---

## Paper 4: Additional Search & Game Playing Questions

### Question 1 (Marks = 30):
A delivery robot needs to navigate through a $10 \times 10$ grid with obstacles to deliver a package from a start point `SSS` $(0,0)$ to a destination point `DDD` $(9,9)$.

*(Grid: $10 \times 10$ matrix with `SSS` at top-left, `DDD` at bottom-right, and shaded high-cost obstacle cells.)*

The grid has the following properties:
- The robot can move up, down, left, right, and diagonally.
- Horizontal and vertical movements: $Cost = 1$.
- Diagonal movements: $Cost = 1.5$.
- Some grid cells contain obstacles, represented as high-cost cells ($Cost = 10$). These cells are not impassable but should be avoided if possible.

Apply **A\* algorithm** to find the optimal path with minimum cost from `SSS` to `DDD`.

### Question 2: (Marks = 20)
You are designing an AI agent for a two-player game played on a $5 \times 5$ grid. The players take turns placing their markers (Player A uses `"X"` and Player B uses `"O"`). The objective is to maximize the player's score based on the following rules:

1. **Scoring Rules:**
   - Each row, column, or diagonal with exactly three of the player's markers (and no opponent markers) gives **5 points**.
   - Each row, column, or diagonal with exactly four of the player's markers (and no opponent markers) gives **10 points**.
   - A completely filled row, column, or diagonal (5 markers of the player) gives **20 points**.
2. **Game Ends:** The game ends when the grid is fully occupied or when no further scoring opportunities exist.
3. **Special Rule:** If a player blocks an opponent's potential "4 in a row," they gain **3 bonus points**.

Implement the **Min-Max algorithm with alpha beta pruning** to solve the problem.