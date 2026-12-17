"""Sonu Sahu website: chhota Flask server.
Chalane ke liye:  pip install -r requirements.txt  phir  python app.py
Browser mein kholein: http://localhost:5000
Bookings bookings.json mein save hoti hain.
Dekhne ke liye pehle ADMIN_KEY set karein, phir /api/bookings?key=AAPKI_KEY kholein.
"""
import json
import os
from datetime import datetime

from flask import Flask, jsonify, request, send_from_directory

BASE = os.path.dirname(os.path.abspath(__file__))
DATA = os.path.join(BASE, "bookings.json")
app = Flask(__name__, static_folder=os.path.join(BASE, "public"), static_url_path="")


def load():
    if not os.path.exists(DATA):
        return []
    with open(DATA, encoding="utf-8") as f:
        return json.load(f)


@app.get("/")
def index():
    return send_from_directory(app.static_folder, "index.html")


@app.post("/api/book")
def book():
    d = request.get_json(silent=True) or {}
    name = str(d.get("name", "")).strip()[:100]
    phone = "".join(c for c in str(d.get("phone", "")) if c.isdigit())
    if not name or len(phone) < 10:
        return jsonify(ok=False, error="naam aur 10 ank ka phone zaroori hai"), 400
    rows = load()
    rows.append({
        "time": datetime.now().isoformat(timespec="seconds"),
        "name": name,
        "phone": phone,
        "type": str(d.get("type", ""))[:100],
        "date": str(d.get("date", ""))[:20],
        "message": str(d.get("message", ""))[:500],
    })
    with open(DATA, "w", encoding="utf-8") as f:
        json.dump(rows, f, ensure_ascii=False, indent=2)
    return jsonify(ok=True)


@app.get("/api/bookings")
def bookings():
    key = os.environ.get("ADMIN_KEY")
    if not key or request.args.get("key") != key:
        return jsonify(error="not allowed"), 403
    return jsonify(load())


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 5000)))
