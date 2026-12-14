import sqlite3
from datetime import datetime
from flask import Flask, request, redirect, url_for, render_template_string

app = Flask(__name__)
DB_NAME = "/tmp/queue_colorful_v6.db"

def init_db():
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS bookings (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                customer_name TEXT NOT NULL,
                phone_number TEXT NOT NULL,
                appearance_details TEXT NOT NULL,
                venue_name TEXT NOT NULL,
                location_details TEXT NOT NULL,
                hourly_rate REAL NOT NULL,
                estimated_hours REAL NOT NULL DEFAULT 1.0,
                tip_amount REAL NOT NULL DEFAULT 0.0,
                platform_fee REAL NOT NULL DEFAULT 0.0,
                rep_payout REAL NOT NULL DEFAULT 0.0,
                total_amount REAL NOT NULL DEFAULT 0.0,
                payment_method TEXT NOT NULL DEFAULT 'Apple Pay',
                alert_preference TEXT NOT NULL,
                lat REAL DEFAULT 42.3314,
                lng REAL DEFAULT -83.0458,
                status TEXT DEFAULT 'SEARCHING',
                representative_name TEXT,
                alert_sent INTEGER DEFAULT 0,
                created_at TEXT NOT NULL
            )
        """)

init_db()

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SKIP-LINE BY FSS | Bespoke Queue Concierge</title>
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    <link rel="stylesheet" href="https://unpkg.com" />
    <script src="https://unpkg.com"></script>
    <style>
        :root {
            --camel: #D4A359;
            --camel-bright: #F59E0B;
            --camel-light: #FEF6E7;
            --royal-blue: #1D4ED8;
            --royal-blue-dark: #1E3A8A;
            --crimson: #E11D48;
            --crimson-dark: #BE123C;
            --emerald: #059669;
            --obsidian: #0F172A;
            --ivory: #F8FAFC;
            --surface: #FFFFFF;
            --muted: #475569;
            --border: #CBD5E1;
        }
        * { box-sizing: border-box; }
        body {
            font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
            background: linear-gradient(135deg, #FEF6E7 0%, #EFF6FF 50%, #FFF1F2 100%);
            color: var(--obsidian);
            margin: 0;
            padding: 0;
            line-height: 1.6;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        .heritage-stripe {
            height: 9px;
            width: 100%;
            background: repeating-linear-gradient(
                90deg,
                #D4A359 0px, #D4A359 32px,
                #1D4ED8 32px, #1D4ED8 42px,
                #FFFFFF 42px, #FFFFFF 48px,
                #E11D48 48px, #E11D48 56px,
                #FFFFFF 56px, #FFFFFF 62px,
                #0F172A 62px, #0F172A 70px
            );
        }
        .navbar {
            background: linear-gradient(120deg, #0F172A 0%, #1E3A8A 60%, #9F1239 100%);
            padding: 28px 32px;
            text-align: center;
            color: #FFFFFF;
            box-shadow: 0 6px 20px rgba(29, 78, 216, 0.2);
        }
        .brand {
            font-family: 'Playfair Display', Georgia, serif;
            font-size: 30px;
            font-weight: 700;
            letter-spacing: 3.5px;
            color: #FFFFFF;
            text-transform: uppercase;
            margin: 0;
            text-shadow: 0 2px 10px rgba(0,0,0,0.25);
        }
        .brand-sub {
            display: inline-block;
            background: var(--camel);
            color: var(--obsidian);
            font-size: 11px;
            letter-spacing: 2.2px;
            text-transform: uppercase;
            font-weight: 800;
            padding: 4px 14px;
            border-radius: 20px;
            margin-top: 8px;
        }
        .container {
            max-width: 800px;
            width: 100%;
            margin: 34px auto;
            padding: 0 20px;
            flex: 1;
        }
        .tabs {
            display: flex;
            background: var(--surface);
            padding: 6px;
            border-radius: 14px;
            margin-bottom: 28px;
            box-shadow: 0 8px 25px rgba(15, 23, 42, 0.08);
            border: 2px solid var(--royal-blue);
        }
        .tab {
            flex: 1;
            text-align: center;
            padding: 13px 16px;
            color: var(--royal-blue);
            text-decoration: none;
            font-weight: 800;
            font-size: 12px;
            letter-spacing: 1.4px;
            text-transform: uppercase;
            border-radius: 10px;
            transition: all 0.25s ease;
        }
        .tab.active {
            background: linear-gradient(90deg, var(--royal-blue) 0%, var(--crimson) 100%);
            color: #FFFFFF;
            box-shadow: 0 4px 12px rgba(225, 29, 72, 0.25);
        }
        .card {
            background: var(--surface);
            padding: 30px;
            margin-bottom: 24px;
            border-radius: 16px;
            border: 1px solid #E2E8F0;
            border-top: 5px solid var(--royal-blue);
            box-shadow: 0 12px 32px rgba(29, 78, 216, 0.07);
        }
        .card h3 {
            font-family: 'Playfair Display', Georgia, serif;
            margin-top: 0;
            margin-bottom: 22px;
            font-size: 23px;
            font-weight: 700;
            color: var(--royal-blue-dark);
            border-bottom: 2px solid var(--camel-light);
            padding-bottom: 12px;
        }
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
        .grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 16px; }
        @media (max-width: 640px) {
            .grid-2, .grid-3 { grid-template-columns: 1fr; }
            .card { padding: 22px; }
        }
        label {
            display: block;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 1.1px;
            text-transform: uppercase;
            color: var(--royal-blue-dark);
            margin-bottom: 7px;
        }
        input, select {
            width: 100%;
            padding: 12px 14px;
            margin-bottom: 18px;
            border: 2px solid #E2E8F0;
            background: #F8FAFC;
            color: var(--obsidian);
            font-family: inherit;
            font-size: 14px;
            font-weight: 500;
            border-radius: 10px;
            transition: all 0.2s;
        }
        input:focus, select:focus {
            outline: none;
            border-color: var(--royal-blue);
            background: #FFFFFF;
            box-shadow: 0 0 0 4px rgba(29, 78, 216, 0.12);
        }
        .pay-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-bottom: 22px;
        }
        @media (max-width: 600px) { .pay-grid { grid-template-columns: repeat(2, 1fr); } }
        .pay-option input[type="radio"] { display: none; }
        .pay-option label {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 13px 8px;
            border: 2px solid #CBD5E1;
            background: #F8FAFC;
            color: var(--obsidian);
            cursor: pointer;
            margin-bottom: 0;
            font-size: 12px;
            font-weight: 800;
            border-radius: 10px;
            transition: all 0.2s;
        }
        .pay-option input[type="radio"]:checked + label {
            background: linear-gradient(135deg, var(--royal-blue) 0%, var(--crimson) 100%);
            color: #FFFFFF;
            border-color: transparent;
            transform: translateY(-1px);
            box-shadow: 0 6px 14px rgba(29, 78, 216, 0.22);
        }
        .ledger-box {
            background: linear-gradient(135deg, #FEF6E7 0%, #EFF6FF 100%);
            border: 2px solid var(--camel);
            border-left: 6px solid var(--crimson);
            border-radius: 12px;
            padding: 18px 20px;
            margin-bottom: 22px;
            font-size: 14px;
        }
        .ledger-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 6px;
            color: var(--obsidian);
            font-weight: 600;
        }
        .ledger-row.total {
            border-top: 2px dashed var(--camel);
            padding-top: 10px;
            margin-top: 10px;
            margin-bottom: 0;
            font-weight: 800;
            font-size: 16px;
            color: var(--royal-blue);
        }
        #picker-map {
            height: 270px;
            width: 100%;
            border: 2px solid var(--royal-blue);
            border-radius: 12px;
            margin-bottom: 8px;
            z-index: 1;
        }
        .map-hint {
            font-size: 12px;
            color: var(--muted);
            margin-bottom: 20px;
            display: block;
            font-weight: 500;
        }
        .mini-map {
            height: 175px;
            width: 100%;
            border: 2px solid #CBD5E1;
            border-radius: 12px;
            margin: 14px 0;
            z-index: 1;
        }
        button {
            width: 100%;
            padding: 15px 20px;
            border: none;
            border-radius: 12px;
            font-family: inherit;
            font-size: 13px;
            font-weight: 800;
            letter-spacing: 1.8px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.25s;
        }
        .btn-blue {
            background: linear-gradient(90deg, var(--royal-blue) 0%, var(--crimson) 100%);
            color: #FFFFFF;
            box-shadow: 0 6px 18px rgba(29, 78, 216, 0.25);
        }
        .btn-blue:hover { opacity: 0.92; transform: translateY(-1px); }
        .btn-camel {
            background: linear-gradient(90deg, #D97706 0%, #F59E0B 100%);
            color: #FFFFFF;
        }
        .btn-crimson {
            background: linear-gradient(90deg, var(--crimson) 0%, #9F1239 100%);
            color: #FFFFFF;
        }
        .badge {
            display: inline-block;
            padding: 5px 12px;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 1.2px;
            text-transform: uppercase;
            border-radius: 20px;
        }
        .SEARCHING { background: #FEF3C7; color: #B45309; border: 1px solid #F59E0B; }
        .HOLDING_SPOT { background: #DBEAFE; color: #1D4ED8; border: 1px solid #3B82F6; }
        .FRONT_OF_LINE { background: #FFE4E6; color: #E11D48; border: 1px solid #F43F5E; }
        .COMPLETED { background: #D1FAE5; color: #059669; border: 1px solid #10B981; }
        .meta-row {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
            font-size: 13px;
            color: var(--muted);
            margin: 12px 0;
        }
        .meta-item strong { color: var(--royal-blue); }
        .client-info-box {
            background: #EFF6FF;
            border-left: 4px solid var(--royal-blue);
            border-radius: 8px;
            padding: 14px 16px;
            margin: 14px 0;
            font-size: 13px;
        }
        .client-info-box div { margin-bottom: 5px; }
        .client-info-box div:last-child { margin-bottom: 0; }
        .alert-banner {
            background: #FFE4E6;
            border-left: 5px solid var(--crimson);
            border-radius: 8px;
            color: var(--crimson-dark);
            padding: 12px 16px;
            font-size: 13px;
            font-weight: 800;
            margin: 14px 0;
        }
        .revenue-summary {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 14px;
            margin-bottom: 24px;
        }
        @media (max-width: 600px) { .revenue-summary { grid-template-columns: 1fr; } }
        .rev-card {
            background: linear-gradient(135deg, var(--royal-blue-dark) 0%, var(--royal-blue) 100%);
            color: #FFFFFF;
            padding: 18px;
            text-align: center;
            border-radius: 14px;
            border-bottom: 4px solid var(--camel);
            box-shadow: 0 8px 20px rgba(29, 78, 216, 0.15);
        }
        .rev-card.crimson-card {
            background: linear-gradient(135deg, var(--crimson-dark) 0%, var(--crimson) 100%);
        }
        .rev-card.emerald-card {
            background: linear-gradient(135deg, #065F46 0%, var(--emerald) 100%);
        }
        .rev-card span {
            display: block;
            font-size: 10px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            color: #FDE68A;
            margin-bottom: 4px;
        }
        .rev-card strong {
            font-family: 'Playfair Display', Georgia, serif;
            font-size: 22px;
        }
        footer {
            background: linear-gradient(90deg, #0F172A 0%, #1E3A8A 50%, #9F1239 100%);
            color: #FFFFFF;
            text-align: center;
            padding: 26px 20px;
            margin-top: 40px;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            border-top: 4px solid var(--camel);
        }
        footer span { color: #FDE68A; }
    </style>
</head>
<body>

<div class="heritage-stripe"></div>
<div class="navbar">
    <h1 class="brand">Skip-Line By FSS</h1>
    <div class="brand-sub">Bespoke On-Demand Queue Concierge</div>
</div>

<div class="container">
    <div class="tabs">
        <a href="/?mode=customer" class="tab {{ 'active' if mode == 'customer' else '' }}">Client Portal</a>
        <a href="/?mode=representative" class="tab {{ 'active' if mode == 'representative' else '' }}">Concierge &amp; Earnings Portal</a>
    </div>

    {% if mode == 'customer' %}
    <div class="card">
        <h3>Reserve a Private Queue Representative</h3>
        <form action="/request_rep" method="POST">
            <div class="grid-2">
                <div>
                    <label>Client Full Name</label>
                    <input type="text" name="customer_name" placeholder="e.g., Jordan Vance" required>
                </div>
                <div>
                    <label>Mobile Number</label>
                    <input type="tel" name="phone_number" placeholder="e.g., (313) 555-0192" required>
                </div>
            </div>

            <label>Attire &amp; Appearance (For Discreet Handoff)</label>
            <input type="text" name="appearance_details" placeholder="e.g., Camel trench coat, royal blue sneakers, leather tote" required>

            <div class="grid-2">
                <div>
                    <label>Establishment or Venue</label>
                    <input type="text" name="venue_name" placeholder="e.g., Downtown Detroit Lounge" required>
                </div>
                <div>
                    <label>Exact Entrance / Queue Point</label>
                    <input type="text" name="location_details" placeholder="e.g., Main valet entrance, north queue" required>
                </div>
            </div>

            <div class="grid-3">
                <div>
                    <label>Hourly Rate ($/hr)</label>
                    <input type="number" id="rate-input" name="hourly_rate" step="1" min="20" value="40" oninput="calcTotal()" required>
                </div>
                <div>
                    <label>Est. Duration (Hrs)</label>
                    <input type="number" id="hours-input" name="estimated_hours" step="0.5" min="0.5" value="1.5" oninput="calcTotal()" required>
                </div>
                <div>
                    <label>Concierge Tip ($)</label>
                    <input type="number" id="tip-input" name="tip_amount" step="1" min="0" value="10" oninput="calcTotal()" required>
                </div>
            </div>

            <div class="ledger-box">
                <div class="ledger-row">
                    <span>Queue Service Subtotal:</span>
                    <span id="subtotal-display">$60.00</span>
                </div>
                <div class="ledger-row">
                    <span>Representative Tip (100% to Sitter):</span>
                    <span id="tip-display">$10.00</span>
                </div>
                <div class="ledger-row total">
                    <span>Total Authorization:</span>
                    <span id="total-display">$70.00</span>
                </div>
            </div>

            <label>Select Express Payment Method</label>
            <div class="pay-grid">
                <div class="pay-option">
                    <input type="radio" id="pay-apple" name="payment_method" value="Apple Pay" checked>
                    <label for="pay-apple">Apple Pay</label>
                </div>
                <div class="pay-option">
                    <input type="radio" id="pay-google" name="payment_method" value="Google Pay">
                    <label for="pay-google">Google Pay</label>
                </div>
                <div class="pay-option">
                    <input type="radio" id="pay-venmo" name="payment_method" value="Venmo">
                    <label for="pay-venmo">Venmo</label>
                </div>
                <div class="pay-option">
                    <input type="radio" id="pay-cashapp" name="payment_method" value="Cash App">
                    <label for="pay-cashapp">Cash App</label>
                </div>
            </div>

            <label>Handoff Notification Preference</label>
            <select name="alert_preference">
                <option value="10 mins before front">SMS Alert — 10 minutes prior to front</option>
                <option value="5 guests away">SMS Alert — 5 guests from entrance</option>
                <option value="At the threshold">Direct Call — Upon reaching threshold</option>
            </select>

            <label>Pin Exact Queue Coordinates</label>
            <div id="picker-map"></div>
            <span class="map-hint">Click anywhere on the map or drag the blue pin to set your representative's exact post.</span>
            <input type="hidden" name="lat" id="lat-input" value="42.3314">
            <input type="hidden" name="lng" id="lng-input" value="-83.0458">

            <button type="submit" class="btn-blue">Authorize &amp; Dispatch Representative</button>
        </form>
    </div>
    {% endif %}

    {% if mode == 'representative' %}
    <div class="revenue-summary">
        <div class="rev-card">
            <span>Gross Bookings</span>
            <strong>${{ "%.2f"|format(stats['gross']) }}</strong>
        </div>
        <div class="rev-card crimson-card">
            <span>FSS 20% Commission</span>
            <strong>${{ "%.2f"|format(stats['fss_cut']) }}</strong>
        </div>
        <div class="rev-card emerald-card">
            <span>Sitter Payout + Tips</span>
            <strong>${{ "%.2f"|format(stats['rep_net']) }}</strong>
        </div>
    </div>
    {% endif %}

    <div class="card" style="border-top-color: var(--crimson);">
        <h3>{{ 'Active Private Reservations' if mode == 'customer' else 'Live Concierge Dispatch & Ledger' }}</h3>
        {% if not bookings %}
            <p style="color: var(--muted); font-size: 14px; font-style: italic;">No active queue engagements at this moment.</p>
        {% endif %}

        {% for b in bookings %}
        <div class="card" style="box-shadow: none; margin-bottom: 20px; padding: 22px; border-top-color: var(--camel);">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
                <strong style="font-family: 'Playfair Display', serif; font-size: 19px; color: var(--royal-blue-dark);">{{ b['venue_name'] }}</strong>
                <span class="badge {{ b['status'] }}">{{ b['status'].replace('_', ' ') }}</span>
            </div>

            <div class="meta-row">
                <div class="meta-item"><strong>Post:</strong> {{ b['location_details'] }}</div>
                <div class="meta-item"><strong>Method:</strong> {{ b['payment_method'] }}</div>
                <div class="meta-item"><strong>Total:</strong> ${{ "%.2f"|format(b['total_amount']) }} (incl. ${{ "%.2f"|format(b['tip_amount']) }} tip)</div>
            </div>

            {% if mode == 'representative' %}
            <div class="ledger-box" style="padding: 12px 16px; margin: 12px 0;">
                <div class="ledger-row">
                    <span>FSS Platform Commission (20%):</span>
                    <strong style="color: var(--crimson);">${{ "%.2f"|format(b['platform_fee']) }}</strong>
                </div>
                <div class="ledger-row" style="margin-bottom: 0;">
                    <span>Representative Net Earnings (80% + Tip):</span>
                    <strong style="color: var(--emerald);">${{ "%.2f"|format(b['rep_payout']) }}</strong>
                </div>
            </div>
            {% endif %}

            {% if b['alert_sent'] %}
            <div class="alert-banner">
                PRIORITY HANDOFF ALERT: Your representative is approaching the entrance. Proceed to venue.
            </div>
            {% endif %}

            <div class="client-info-box">
                <div><strong>Client:</strong> {{ b['customer_name'] }} &bull; {{ b['phone_number'] }}</div>
                <div><strong>Identification:</strong> {{ b['appearance_details'] }}</div>
                <div><strong>Alert Protocol:</strong> {{ b['alert_preference'] }}</div>
                {% if b['representative_name'] %}
                <div><strong>Assigned Concierge:</strong> {{ b['representative_name'] }}</div>
                {% endif %}
            </div>

            <div id="mini-map-{{ b['id'] }}" class="mini-map" data-lat="{{ b['lat'] }}" data-lng="{{ b['lng'] }}"></div>

            {% if mode == 'representative' %}
                {% if b['status'] == 'SEARCHING' %}
                <form action="/accept_booking/{{ b['id'] }}" method="POST" style="display: flex; gap: 10px; margin-top: 14px;">
                    <input type="text" name="representative_name" placeholder="Concierge Full Name" required style="margin-bottom: 0;">
                    <button type="submit" class="btn-blue" style="width: auto; white-space: nowrap;">Accept Assignment</button>
                </form>
                {% elif b['status'] == 'HOLDING_SPOT' %}
                <div class="grid-2" style="margin-top: 14px;">
                    <form action="/send_alert/{{ b['id'] }}" method="POST">
                        <button type="submit" class="btn-camel">Dispatch Handoff Alert</button>
                    </form>
                    <form action="/update_status/{{ b['id'] }}" method="POST">
                        <input type="hidden" name="status" value="FRONT_OF_LINE">
                        <button type="submit" class="btn-crimson">At Front of Queue</button>
                    </form>
                </div>
                {% elif b['status'] == 'FRONT_OF_LINE' %}
                <form action="/update_status/{{ b['id'] }}" method="POST" style="margin-top: 14px;">
                    <input type="hidden" name="status" value="COMPLETED">
                    <button type="submit" class="btn-blue">Finalize &amp; Release Funds</button>
                </form>
                {% endif %}
            {% endif %}
        </div>
        {% endfor %}
    </div>
</div>

<footer>
    &copy; 2026 <span>Skip-Line By FSS</span> &bull; All Rights Reserved &bull; Private Queue Concierge
</footer>

<script>
    function calcTotal() {
        const rate = parseFloat(document.getElementById('rate-input')?.value) || 0;
        const hrs = parseFloat(document.getElementById('hours-input')?.value) || 0;
        const tip = parseFloat(document.getElementById('tip-input')?.value) || 0;
        const sub = rate * hrs;
        const total = sub + tip;
        if (document.getElementById('subtotal-display')) {
            document.getElementById('subtotal-display').innerText = '$' + sub.toFixed(2);
            document.getElementById('tip-display').innerText = '$' + tip.toFixed(2);
            document.getElementById('total-display').innerText = '$' + total.toFixed(2);
        }
    }

    window.addEventListener('load', function() {
        const pickerEl = document.getElementById('picker-map');
        if (pickerEl && typeof L !== 'undefined') {
            const defaultLat = 42.3314;
            const defaultLng = -83.0458;
            const map = L.map('picker-map').setView([defaultLat, defaultLng], 15);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '&copy; OpenStreetMap contributors',
                maxZoom: 19
            }).addTo(map);

            const marker = L.marker([defaultLat, defaultLng], { draggable: true }).addTo(map);

            function updateCoords(lat, lng) {
                document.getElementById('lat-input').value = lat.toFixed(6);
                document.getElementById('lng-input').value = lng.toFixed(6);
            }

            marker.on('dragend', function() {
                const pos = marker.getLatLng();
                updateCoords(pos.lat, pos.lng);
            });

            map.on('click', function(e) {
                marker.setLatLng(e.latlng);
                updateCoords(e.latlng.lat, e.latlng.lng);
            });

            setTimeout(() => map.invalidateSize(), 300);
        }

        document.querySelectorAll('.mini-map').forEach(el => {
            if (typeof L !== 'undefined') {
                const lat = parseFloat(el.dataset.lat);
                const lng = parseFloat(el.dataset.lng);
                const m = L.map(el.id, { zoomControl: false, attributionControl: false }).setView([lat, lng], 15);
                L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                    maxZoom: 19
                }).addTo(m);
                L.marker([lat, lng]).addTo(m);
                setTimeout(() => m.invalidateSize(), 300);
            }
        });
    });
</script>

</body>
</html>
"""

@app.route("/")
def index():
    mode = request.args.get("mode", "customer")
    with sqlite3.connect(DB_NAME) as conn:
        conn.row_factory = sqlite3.Row
        bookings = conn.execute("SELECT * FROM bookings ORDER BY id DESC").fetchall()
        stats_row = conn.execute("""
            SELECT
                COALESCE(SUM(total_amount), 0) AS gross,
                COALESCE(SUM(platform_fee), 0) AS fss_cut,
                COALESCE(SUM(rep_payout), 0) AS rep_net
            FROM bookings
        """).fetchone()
    return render_template_string(HTML_TEMPLATE, bookings=bookings, mode=mode, stats=stats_row)

@app.route("/request_rep", methods=["POST"])
def request_rep():
    rate = float(request.form["hourly_rate"])
    hours = float(request.form.get("estimated_hours", 1.0))
    tip = float(request.form.get("tip_amount", 0.0))

    service_subtotal = round(rate * hours, 2)
    fss_commission = round(service_subtotal * 0.20, 2)
    rep_earnings = round((service_subtotal - fss_commission) + tip, 2)
    total_charge = round(service_subtotal + tip, 2)

    with sqlite3.connect(DB_NAME) as conn:
        conn.execute("""
            INSERT INTO bookings (
                customer_name, phone_number, appearance_details,
                venue_name, location_details, hourly_rate,
                estimated_hours, tip_amount, platform_fee,
                rep_payout, total_amount, payment_method,
                alert_preference, lat, lng, created_at
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            request.form["customer_name"],
            request.form["phone_number"],
            request.form["appearance_details"],
            request.form["venue_name"],
            request.form["location_details"],
            rate,
            hours,
            tip,
            fss_commission,
            rep_earnings,
            total_charge,
            request.form.get("payment_method", "Apple Pay"),
            request.form["alert_preference"],
            float(request.form.get("lat", 42.3314)),
            float(request.form.get("lng", -83.0458)),
            datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        ))
    return redirect(url_for("index", mode="customer"))

@app.route("/accept_booking/<int:booking_id>", methods=["POST"])
def accept_booking(booking_id):
    representative_name = request.form["representative_name"]
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute(
            "UPDATE bookings SET status = 'HOLDING_SPOT', representative_name = ? WHERE id = ?",
            (representative_name, booking_id)
        )
    return redirect(url_for("index", mode="representative"))

@app.route("/send_alert/<int:booking_id>", methods=["POST"])
def send_alert(booking_id):
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute("UPDATE bookings SET alert_sent = 1 WHERE id = ?", (booking_id,))
    return redirect(url_for("index", mode="representative"))

@app.route("/update_status/<int:booking_id>", methods=["POST"])
def update_status(booking_id):
    new_status = request.form["status"]
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute("UPDATE bookings SET status = ? WHERE id = ?", (new_status, booking_id))
    return redirect(url_for("index", mode="representative"))

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
