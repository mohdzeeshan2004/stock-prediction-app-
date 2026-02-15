# 🌐 Streamlit Web App - Stock Price Prediction

## What is Streamlit?

Streamlit is a Python library that turns data scripts into shareable web apps with **zero frontend experience needed**. It's perfect for creating interactive data science applications!

---

## 📋 Prerequisites

- Python 3.7+
- pip or conda
- Terminal/Command Prompt

---

## 🚀 Installation & Setup

### Step 1: Install Dependencies

Run this command to install all required packages:

```bash
pip install streamlit numpy pandas matplotlib scikit-learn plotly
```

**Or install from the requirements file:**

```bash
pip install -r requirements.txt streamlit plotly
```

### Step 2: Download the File

Download: `streamlit_app.py`

Save it in a folder on your computer.

---

## ▶️ How to Run

### **Quick Start (3 Commands)**

```bash
# Navigate to the folder with the file
cd /path/to/folder

# Run the Streamlit app
streamlit run streamlit_app.py
```

**That's it!** The app will open in your default web browser at `http://localhost:8501`

---

## 🖥️ Step-by-Step by Operating System

### **Windows**

1. Open Command Prompt (Win + R, type `cmd`)
2. Navigate to your folder:
   ```bash
   cd C:\Users\YourName\Downloads\stocks
   ```
3. Install packages:
   ```bash
   pip install streamlit numpy pandas matplotlib scikit-learn plotly
   ```
4. Run the app:
   ```bash
   streamlit run streamlit_app.py
   ```
5. Browser opens automatically at `http://localhost:8501`

### **Mac**

1. Open Terminal (Cmd + Space, type `terminal`)
2. Navigate to folder:
   ```bash
   cd ~/Downloads/stocks
   ```
3. Install packages:
   ```bash
   pip3 install streamlit numpy pandas matplotlib scikit-learn plotly
   ```
4. Run the app:
   ```bash
   streamlit run streamlit_app.py
   ```
5. Press Enter and open `http://localhost:8501` in browser

### **Linux**

1. Open Terminal (Ctrl + Alt + T)
2. Navigate to folder:
   ```bash
   cd ~/stocks
   ```
3. Install packages:
   ```bash
   pip3 install streamlit numpy pandas matplotlib scikit-learn plotly
   ```
4. Run the app:
   ```bash
   streamlit run streamlit_app.py
   ```
5. Open `http://localhost:8501` in your browser

---

## 🎯 Features Overview

### **Sidebar Settings**

The left sidebar lets you customize:

1. **Data Parameters**
   - Lookback Period (10-120 days)
   - Test Set Size (10-40%)

2. **LSTM Parameters**
   - Hidden Layer Sizes
   - Number of Epochs

3. **SVR Parameters**
   - Kernel Type (rbf, linear, poly)
   - C Parameter
   - Epsilon Value

4. **Data Source**
   - Synthetic (Demo Data) - works immediately
   - Real Stock Data (Yahoo Finance) - requires internet

### **Main Tabs**

**📊 Predictions Tab**
- Interactive price prediction charts
- Individual model visualizations
- Hover over charts for details

**📈 Metrics Tab**
- Performance metrics for both models
- RMSE, MAE, R², MAPE, Direction Accuracy
- Detailed comparison table

**🎯 Comparison Tab**
- Side-by-side model comparison
- Error metrics bar charts
- Winner announcement with improvement %

**📉 Analysis Tab**
- Residual analysis for both models
- Error distribution visualization
- Statistical summary of residuals

---

## 💡 Usage Examples

### Example 1: Test with Synthetic Data (Immediate Results)

1. Run: `streamlit run streamlit_app.py`
2. Leave sidebar settings at defaults
3. Select "Synthetic (Demo)" as data source
4. App loads and trains immediately
5. Explore all 4 tabs to see results

### Example 2: Use Real Apple Stock Data

1. Run the app
2. In sidebar, select "Real Stock Data (Yahoo Finance)"
3. Enter ticker: `AAPL`
4. Select years: `2`
5. Click anywhere to trigger data load
6. Wait for models to train
7. View results

### Example 3: Fine-tune LSTM Parameters

1. Run the app
2. In sidebar under "LSTM Parameters":
   - Adjust hidden layer sizes
   - Increase epochs to 200
3. Change lookback to 90 days
4. See how results change

### Example 4: Compare Different SVR Kernels

1. Run the app with default settings
2. Note SVR RMSE value
3. Change SVR Kernel to "linear"
4. Observe performance difference
5. Try "poly" kernel

---

## 🌐 Access from Other Devices

### On Same Network

Once running, you can access from other computers/phones on the same network:

1. Find your computer's IP address:
   - **Windows:** Open CMD, type `ipconfig`, look for "IPv4 Address"
   - **Mac/Linux:** Open Terminal, type `ifconfig`, look for "inet"

2. From another device, open browser and go to:
   ```
   http://YOUR_IP_ADDRESS:8501
   ```

### Example:
If your IP is `192.168.1.100`, open:
```
http://192.168.1.100:8501
```

---

## 📊 Interpreting Results

### RMSE (Root Mean Squared Error)
- **What it is:** Average error in dollars
- **Lower is better:** $5 error is better than $10
- **How to use:** Compare between models

### R² Score
- **Range:** 0 to 1
- **Meaning:** How much variance model explains
- **0.7 = Explains 70% of price movement**
- **Higher is better**

### MAPE (Mean Absolute Percentage Error)
- **What it is:** Percentage error
- **Good range:** 2-5% for stock prices
- **Use:** Compare across different stocks

### Direction Accuracy
- **Meaning:** % of correct up/down predictions
- **50% = Same as random guess**
- **Higher is better**

---

## ⚠️ Common Issues & Solutions

### Issue: "ModuleNotFoundError: No module named 'streamlit'"

**Solution:**
```bash
pip install streamlit
```

### Issue: "port 8501 is already in use"

**Solution:** Run on different port:
```bash
streamlit run streamlit_app.py --server.port 8502
```

### Issue: Data takes forever to load

**Solution:**
- Reduce lookback period
- Use synthetic data instead
- Check internet connection if using real data

### Issue: "No data for ticker XXXX"

**Solution:**
- Check ticker spelling (e.g., AAPL not Apple)
- Use major stocks: AAPL, MSFT, GOOGL, TSLA
- Try synthetic data instead

### Issue: App closes after running

**Solution:** Don't close terminal/CMD window. Keep it open while using the app.

---

## 🎨 Customization

### Change Default Parameters

Edit the file and find these lines:

```python
lookback = st.slider("Lookback Period (days)", 10, 120, 60)  # Change 60
test_size = st.slider("Test Set Size (%)", 10, 40, 20)  # Change 20
lstm_epochs = st.slider("Number of Epochs", 50, 500, 100)  # Change 100
svr_c = st.slider("SVR C Parameter", 0.1, 500.0, 100.0)  # Change 100.0
```

### Change Default Stock Ticker

Find this line:
```python
stock_ticker = st.text_input("Enter Stock Ticker", "AAPL")  # Change AAPL
```

Change `"AAPL"` to your preferred ticker.

### Add More Data Sources

You can extend the app to include:
- CSV file uploads
- API integrations
- Database connections

---

## 🚀 Advanced Features

### Deploy to Web (Free Options)

**Streamlit Cloud (Recommended)**

1. Create GitHub account
2. Upload your files to GitHub
3. Go to share.streamlit.io
4. Connect your GitHub repo
5. App is live on the internet!

**Heroku (Free Tier Available)**

1. Create Heroku account
2. Deploy from GitHub
3. App runs on `yourappname.herokuapp.com`

**AWS / Google Cloud**
- More advanced but powerful options

---

## 📈 Performance Tips

### For Faster Execution:

1. **Reduce lookback period** (60 → 30)
2. **Reduce epochs** (100 → 50)
3. **Use synthetic data** (no download delay)
4. **Smaller hidden layers** (100,50 → 50,25)

### For More Accurate Results:

1. **Increase epochs** (100 → 200)
2. **Increase lookback** (60 → 90)
3. **Use more data** (2 years → 5 years)
4. **Fine-tune SVR parameters**

---

## 🔄 Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `C` | Clear cache |
| `R` | Rerun script |
| `Enter` | Run script |
| `S` | Save app config |

---

## 📝 Example Workflow

1. **Start app:** `streamlit run streamlit_app.py`
2. **Load synthetic data** (immediate)
3. **View default predictions** (📊 tab)
4. **Check metrics** (📈 tab)
5. **Compare models** (🎯 tab)
6. **Analyze errors** (📉 tab)
7. **Adjust parameters** in sidebar
8. **View changes instantly**
9. **Try real data** if desired
10. **Export or share results**

---

## 💾 Export Results

### Save Charts

1. Hover over any Plotly chart
2. Click camera icon (top right)
3. Chart saves as PNG

### Copy Data

1. Click on any data table
2. Highlight and copy
3. Paste to Excel/Google Sheets

### Share App

If deployed to Streamlit Cloud:
```
https://yourapp-streamlit.app
```

Share this link with anyone!

---

## 🔐 Security Notes

- **Local Only:** Default setup is localhost only
- **If Sharing:** Anyone with IP address can access
- **For Public:** Deploy to Streamlit Cloud (built-in security)
- **No Data Saved:** App doesn't store user data by default

---

## 📚 Learning Resources

- **Streamlit Docs:** https://docs.streamlit.io
- **Plotly Docs:** https://plotly.com/python/
- **Scikit-learn:** https://scikit-learn.org
- **Stock Market Basics:** Investopedia

---

## 🎓 Next Steps

1. ✅ Run the basic app
2. 📊 Experiment with parameters
3. 💾 Add custom data sources
4. 🎨 Customize the UI
5. 🌐 Deploy to web
6. 📱 Access from phone/tablet
7. 👥 Share with others

---

## ❓ Troubleshooting Checklist

- [ ] Python installed? (`python --version`)
- [ ] Packages installed? (`pip install streamlit...`)
- [ ] File in correct folder?
- [ ] Running from correct directory?
- [ ] Port 8501 available?
- [ ] Internet working (for real data)?

---

## 🎉 You're Ready!

Just run:
```bash
streamlit run streamlit_app.py
```

And enjoy the interactive stock prediction app! 🚀

---

## 📞 Getting Help

**If app won't start:**
1. Check Python version: `python --version`
2. Reinstall packages: `pip install --upgrade streamlit`
3. Try different port: `streamlit run streamlit_app.py --server.port 8502`

**If predictions seem wrong:**
1. Check data source
2. Verify parameters
3. Try synthetic data
4. Check console for errors

**If slow performance:**
1. Reduce lookback period
2. Use fewer epochs
3. Reduce hidden layer sizes
4. Use synthetic data

---

Good luck! 🌟
