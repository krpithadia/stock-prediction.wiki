<!DOCTYPE html>
<html lang="en">
<head>

</head>
<body>
    <h1>Wiki Home</h1>
    <p>Welcome to the <strong>Stock Prediction Project Wiki</strong>! This project uses Python and machine learning to predict future stock prices for selected companies, particularly focusing on Indian stocks such as Tata Consultancy Services (TCS), Reliance Industries (Reliance), and State Bank of India (SBI).</p>

    <h2>Contents</h2>
    <ol>
        <li><a href="#introduction">Introduction</a></li>
        <li><a href="#getting-started">Getting Started</a></li>
        <li><a href="#project-structure">Project Structure</a></li>
        <li><a href="#data-acquisition">Data Acquisition</a></li>
        <li><a href="#data-preprocessing">Data Preprocessing</a></li>
        <li><a href="#model-building">Model Building</a></li>
        <li><a href="#performance-evaluation">Performance Evaluation</a></li>
        <li><a href="#visualization">Visualization</a></li>
        <li><a href="#future-predictions">Future Predictions</a></li>
        <li><a href="#contributing">Contributing</a></li>
        <li><a href="#license">License</a></li>
        <li><a href="#acknowledgments">Acknowledgments</a></li>
    </ol>

    <h2 id="introduction">Introduction</h2>
    <p>The Stock Prediction Project aims to forecast future stock prices using historical data and machine learning models. By leveraging technical indicators and various machine learning techniques, the project provides a foundation for predicting stock prices and making informed investment decisions.</p>

    <h2 id="getting-started">Getting Started</h2>
    <h3>Prerequisites</h3>
    <p>Ensure you have the following software installed:</p>
    <ul>
        <li>Python 3.x</li>
        <li>Git</li>
    </ul>

    <h3>Installation</h3>
    <p>Clone the Repository:</p>
    <pre><code>git clone https://github.com/krpithadia/stock-prediction.git
cd stock-prediction</code></pre>
    <p>Create and Activate a Virtual Environment:</p>
    <pre><code>python3 -m venv venv
source venv/bin/activate</code></pre>
    <p>Install Dependencies:</p>
    <pre><code>pip install -r requirements.txt</code></pre>

    <h3>Usage</h3>
    <p>Run the Script:</p>
    <pre><code>python stock_prediction.py</code></pre>
    <p>The script will fetch data, preprocess it, build and evaluate the model, visualize the results, and predict the next day's closing price for the selected stocks.</p>

    <h2 id="project-structure">Project Structure</h2>
    <ul>
        <li><strong>stock_prediction.py</strong>: Main script containing the logic for data acquisition, preprocessing, model building, evaluation, and visualization.</li>
        <li><strong>.gitignore</strong>: Specifies files and directories to be ignored by Git.</li>
        <li><strong>README.md</strong>: Overview of the project, installation instructions, usage details, and more.</li>
    </ul>

    <h2 id="data-acquisition">Data Acquisition</h2>
    <h3>Fetching Historical Data</h3>
    <p>The project uses the <code>yfinance</code> library to fetch historical stock data from Yahoo Finance. This data includes information like Open, High, Low, Close prices, and Volume.</p>
    <pre><code>import yfinance as yf

# Fetch data for a specific ticker symbol
ticker_symbol = 'TCS.NS'  # Example: Tata Consultancy Services
data = yf.download(ticker_symbol, period='5y')</code></pre>

    <h2 id="data-preprocessing">Data Preprocessing</h2>
    <h3>Handling Missing Values</h3>
    <p>Stock data may have missing values, which need to be handled to ensure the model can be trained effectively.</p>
    <pre><code># Drop rows with missing values
data = data.dropna()</code></pre>

    <h3>Feature Engineering</h3>
    <p>Creating additional features can help improve the model's performance. Common features include moving averages and daily returns.</p>
    <pre><code># Calculate Moving Averages
data['MA10'] = data['Close'].rolling(window=10).mean()
data['MA50'] = data['Close'].rolling(window=50).mean()

# Calculate Daily Return
data['Daily Return'] = data['Close'].pct_change()

# Create the target variable (Future Close Price)
data['Future Close'] = data['Close'].shift(-1)

# Drop rows with NaN values created by shifting
data = data.dropna()</code></pre>

    <h2 id="model-building">Model Building</h2>
    <h3>Defining Features and Target Variable</h3>
    <p><strong>Features:</strong></p>
    <ul>
        <li>Close</li>
        <li>MA10</li>
        <li>MA50</li>
        <li>Daily Return</li>
    </ul>
    <p><strong>Target Variable:</strong></p>
    <p>The target variable is the output we want to predict, which is the <code>Future Close</code> price (shifted one day ahead).</p>
    <pre><code># Define features and target
features = ['Close', 'MA10', 'MA50', 'Daily Return']
X = data[features]
y = data['Future Close']</code></pre>

    <h3>Splitting the Data</h3>
    <p><strong>Training and Testing Sets:</strong></p>
    <p>The data is split into training and testing sets to evaluate the model's performance.</p>
    <pre><code>from sklearn.model_selection import train_test_split

# Split the data into training and testing sets (80% train, 20% test)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, shuffle=False)</code></pre>

    <h3>Scaling the Features</h3>
    <p><strong>Normalization:</strong></p>
    <p>Scaling the features ensures that they are on a similar scale, which can improve the model's performance.</p>
    <pre><code>from sklearn.preprocessing import MinMaxScaler

# Initialize the scaler
scaler = MinMaxScaler()

# Fit the scaler on the training data and transform both training and testing data
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)</code></pre>

    <h3>Building and Training the Model</h3>
    <p><strong>Linear Regression:</strong></p>
    <pre><code>from sklearn.linear_model import LinearRegression

# Initialize the model
model = LinearRegression()

# Train the model
model.fit(X_train_scaled, y_train)</code></pre>

    <h2 id="performance-evaluation">Performance Evaluation</h2>
    <h3>Making Predictions