![Animated illustration of Heart risk study](docs/project-motion.svg)

# Framingham logistic regression study

This educational notebook uses six variables to explore the TenYearCHD label in 4,240 source records. It examines age, the recorded sex indicator, cigarettes per day, total cholesterol, systolic blood pressure and glucose.

**[Open the notebook on GitHub](ML%20-%20Heart%20Disease%20Prediction%20Using%20Logistic%20Regression/project.ipynb)**

## Reproduce the experiment

Use the included framingham.csv in the same directory as the notebook.

From the repository root, run these commands in a fresh Python 3.12 environment.

```sh
python -m pip install jupyterlab numpy matplotlib seaborn scikit-learn pandas
python -m jupyter lab "ML - Heart Disease Prediction Using Logistic Regression/project.ipynb"
```

Select the environment’s kernel and run the cells in order. The working directory should be the notebook’s folder.

## Reading the result

After removing incomplete rows, the notebook splits by class and fits the scaler on training data only. Read the class breakdown and confusion matrix alongside accuracy. Complete-case selection may bias the sample. This exercise has no clinical validation and must not guide patient care.

---

<p align="center">
  <a href="https://github.com/rishav-84ya"><img src="https://raw.githubusercontent.com/rishav-84ya/rishav-84ya/main/art/rishav.png" width="54" height="54" alt="Rishav Chaurasiya pixel portrait"></a><br>
  <strong>Rishav Chaurasiya</strong><br>
  <a href="https://github.com/rishav-84ya">GitHub profile · @rishav-84ya</a> &nbsp; · &nbsp; <a href="https://github.com/rishav-84ya/ML---Heart-Disease-Prediction-Using-Logistic-Regression">Repository</a> &nbsp; · &nbsp; <a href="https://github.com/rishav-84ya?tab=repositories">All projects</a>
</p>
