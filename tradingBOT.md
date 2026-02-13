#KURULUM

pip install python-binance pandas ta

###

import pandas as pd
from binance.client import Client
import ta
import time

API_KEY = "API_KEY"
API_SECRET = "API_SECRET"

client = Client(API_KEY, API_SECRET)

symbol = "BTCUSDT"
interval = Client.KLINE_INTERVAL_1HOUR
quantity = 0.001  # örnek miktar

def get_data():
    klines = client.get_klines(symbol=symbol, interval=interval, limit=200)
    df = pd.DataFrame(klines, columns=[
        'time','open','high','low','close','volume',
        'close_time','qav','num_trades',
        'taker_base_vol','taker_quote_vol','ignore'
    ])
    df['close'] = df['close'].astype(float)
    return df

def check_signal(df):
    df['ema20'] = ta.trend.ema_indicator(df['close'], window=20)
    df['ema50'] = ta.trend.ema_indicator(df['close'], window=50)

    last = df.iloc[-1]

    if last['ema20'] > last['ema50']:
        return "BUY"
    elif last['ema20'] < last['ema50']:
        return "SELL"
    else:
        return "HOLD"

def place_order(signal):
    if signal == "BUY":
        print("ALIM SİNYALİ")
        # client.order_market_buy(symbol=symbol, quantity=quantity)

    elif signal == "SELL":
        print("SATIŞ SİNYALİ")
        # client.order_market_sell(symbol=symbol, quantity=quantity)

while True:
    df = get_data()
    signal = check_signal(df)
    place_order(signal)
    time.sleep(3600)
