# Data Analysis and Visualization: Importing and Plotting Sensor Data

**Version**: 1.0  
**Last Updated**: December 2025  
**Product**: MATLAB R2019b or later

---

## Overview

This guide details the workflow for importing tabular data from CSV files and visualizing it using standard MATLAB plotting functions. It focuses on time-series analysis and variable correlation using `readtable`, `plot`, and `scatter`.

**In this guide, you will learn how to:**
1.  Import CSV data into a MATLAB `table`.
2.  Validate data types and integrity.
3.  Visualize time-series trends using Line Plots.
4.  Analyze variable correlations using Scatter Plots.

---

## Prerequisites

Before proceeding, ensure you have:
*   **MATLAB R2019b** or a later version installed.
*   Basic familiarity with the MATLAB Command Window and Workspace.

> [!NOTE]
> This guide assumes your data is stored in a standard CSV (Comma-Separated Values) format. If your data uses a different delimiter (e.g., Tab or Semicolon), MATLAB's `readtable` can often detect it automatically, or you can specify it using the `'Delimiter'` name-value pair.

---

## 1. Environment Setup

To ensure this guide is reproducible, run the following script to generate a sample dataset in your current working directory. If you already have your own data, you may skip this step.

**Action**: Copy and paste the following code into the internal MATLAB Editor or Command Window and run it.

```matlab
% Generate sample sensor data
numSamples = 100;
timeData = (0:numSamples-1)'; % Time in seconds
voltageData = 3.3 * sin(2 * pi * 0.05 * timeData) + 0.1 * randn(numSamples, 1);
tempData = 25 + 0.5 * voltageData + 0.2 * randn(numSamples, 1);

% Create a table
sensorTable = table(timeData, voltageData, tempData, ...
    'VariableNames', {'Time', 'Voltage', 'Temperature'});

% Write to CSV file
writetable(sensorTable, 'sensor_data.csv');
disp('Success: "sensor_data.csv" has been created.');
```

---

## 2. Importing Data

The `readtable` function is the primary tool for loading tabular data. It automatically detects column headers and infers data types.

**Step 1: Load the file**
Execute the following command to read the CSV file into a table variable named `data`.

```matlab
data = readtable('sensor_data.csv');
```

**Step 2: Verify the import**
Always inspect the first few rows to confirm headers and data align correctly.

```matlab
% Display the first 5 rows
head(data, 5)
```

**Expected Output:**
```text
    Time    Voltage    Temperature
    ____    _______    ___________
    0       0.051      25.12      
    1       1.023      25.61      
    ...
```

> [!TIP]
> Use the `summary(data)` command to get a quick statistical overview (Min, Max, Median) of each variable in your table.

---

## 3. Visualizing Time-Series Data

Use the `plot` function to visualize how a variable changes over time. We will plot the `Voltage` column against the `Time` column.

**Workflow:**
1.  Initialize a new figure window.
2.  Plot the independent variable (`Time`) on the x-axis and the dependent variable (`Voltage`) on the y-axis.
3.  Add standard labels and grid lines for readability.

```matlab
figure('Name', 'Sensor Analysis', 'NumberTitle', 'off'); % Create named figure
plot(data.Time, data.Voltage, 'b-', 'LineWidth', 1.5);   % Blue solid line

% Apply professional formatting
grid on;
title('Sensor Voltage Over Time');
xlabel('Time (s)');
ylabel('Voltage (V)');
xlim([0 max(data.Time)]); % Tighten x-axis limits
```

**Key Parameters:**
*   `'b-'`: Specifies a **b**lue solid line.
*   `'LineWidth', 1.5`: Increases line thickness for better visibility in reports.

---

## 4. Analyzing Correlations

To determine if there is a relationship between two variables (e.g., does Temperature increase with Voltage?), use a `scatter` plot.

```matlab
figure('Name', 'Data Correlation', 'NumberTitle', 'off');
scatter(data.Voltage, data.Temperature, 30, 'filled', 'MarkerFaceColor', [0.85 0.33 0.10]);

grid on;
title('Correlation: Voltage vs. Temperature');
xlabel('Voltage (V)');
ylabel('Temperature (°C)');
```

**Interpretation:**
*   **Linear Trend**: If points cluster along a diagonal line, the variables are positively correlated.
*   **Scattered Cloud**: If points are randomly distributed, there is likely no direct correlation.

---

## Troubleshooting

Common errors encountered during this workflow:

| Error Message | Probable Cause | Solution |
| :--- | :--- | :--- |
| `Error using readtable: File not found...` | The file is not in the Current Folder. | Run `pwd` to check your location, or use the full file path (e.g., `'C:\Data\file.csv'`). |
| `Unrecognized property 'Time'` | Case sensitivity matching error. | Check `data.Properties.VariableNames` to see actual column names (e.g., `time` vs `Time`). |
| `Undefined variable "data"` | The import step was skipped or failed. | Re-run the `data = readtable(...)` command. |

> [!WARNING]
> **Data Cleaning**: Real-world data often contains missing values (`NaN`). If your plot is blank or discontinuous, try removing missing rows before plotting:
> ```matlab
> cleanData = rmmissing(data);
> plot(cleanData.Time, cleanData.Voltage);
> ```

---

## See Also
*   [readtable Documentation](https://www.mathworks.com/help/matlab/ref/readtable.html)
*   [plot Documentation](https://www.mathworks.com/help/matlab/ref/plot.html)
*   [Clean Data with Live Tasks](https://www.mathworks.com/help/matlab/data_analysis/clean-messy-data.html)
