# PRINTPREIS 2.0 – technischer Startplan

## Ziel
PRINTPREIS 2.0 wird parallel zur bestehenden Version 1.0 entwickelt. Die bestehende App und ihre GitHub-Pages-Adresse bleiben unverändert.

## Festgelegte Produktentscheidungen
- Eigenständige Marke: PRINTPREIS
- Zielmarkt: international
- Kontomodell: kostenlos + Premium-Abo
- Anmeldung und Datensynchronisierung: Supabase Auth + PostgreSQL
- Zahlungsabwicklung für Premium: Stripe (erst nach dem Kernprodukt)
- Mobile-first, weiterhin als installierbare Web-App/PWA

## Architektur
- Frontend: bestehende HTML/CSS/JavaScript-Basis zunächst weiterverwenden und schrittweise modularisieren.
- Authentifizierung: Supabase Auth (E-Mail/Passwort; weitere Login-Methoden später).
- Datenbank: Supabase PostgreSQL.
- Sicherheit: Row Level Security (RLS) auf allen nutzerbezogenen Tabellen; jeder Datensatz gehört genau einem angemeldeten Nutzer.
- Abos: Premium-Status wird serverseitig über Stripe-Webhooks gepflegt. Niemals Zahlungsstatus oder Premium-Rechte allein anhand eines Frontend-Werts vertrauen.
- Geheimnisse: Supabase Service-Role-Key und Stripe Secret Key dürfen niemals im Browser oder Git-Repository liegen. Im Frontend darf nur der öffentliche Supabase-Anon/Publishable-Key verwendet werden.

## Vorgeschlagenes Datenmodell
- profiles: user_id (Verweis auf auth.users), display_name, preferred_currency, preferred_language, created_at
- materials: id, user_id, name, price_per_kg, density_optional, created_at, updated_at
- printers: id, user_id, name, power_kw, machine_cost_per_hour, created_at, updated_at
- orders: id, user_id, title, material_id_optional, material_grams, print_hours, labor_minutes, selling_price, currency, status, created_at, updated_at
- subscriptions: user_id, stripe_customer_id, stripe_subscription_id, plan, status, current_period_end

## Umsetzungsreihenfolge
1. Supabase-Projekt erstellen und Zugangsdaten sicher konfigurieren.
2. Datenbankschema und RLS-Regeln einrichten.
3. Registrierung, Login, Logout und Passwort-Reset ergänzen.
4. Bestehende Material- und Auftragsdaten mit Nutzerkonto synchronisieren; lokale Daten bleiben bis zur bestätigten Synchronisierung erhalten.
5. Free-Limits und Premium-Funktionen serverseitig absichern.
6. Stripe Checkout und Webhooks ergänzen.
7. Tests für Datenschutz, Nutzertrennung, Offline-Verhalten und mobile Bedienung durchführen.

## Vor dem Start
Es werden noch ein Supabase-Projekt und dessen Projekt-URL sowie der öffentliche Publishable/Anon-Key benötigt. Der Service-Role-Key und Stripe-Geheimschlüssel werden nicht im Chat geteilt und nicht in den Quellcode geschrieben.
