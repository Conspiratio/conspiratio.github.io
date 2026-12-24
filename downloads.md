---
title: Downloads
permalink: /downloads/
redirect_from:
  - /download.html
---

## Der neue Client (Godot)

Conspiratio wurde von Grund auf neu gebaut: derselbe Spielinhalt, neue Oberfläche, Godot 4.7
statt WinForms. Die erste Fassung ist eine **Beta zum Testen** für Windows, Linux und macOS.

<p><a class="knopf" href="https://github.com/Conspiratio/Conspiratio.Godot/releases/tag/v0.9.0-godot-beta">Version 0.9.0-godot-beta herunterladen</a></p>

<p>
  24.12.2026 ·
  <a href="https://github.com/Conspiratio/Conspiratio.Godot/blob/main/CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Conspiratio/Conspiratio.Godot">Quellcode</a>
</p>

Der Knopf führt zur Release-Seite auf GitHub. Dort liegen die Pakete für alle drei Systeme und
eine Anleitung für den ersten Start.

<p class="hinweis">
  Spielstände aus dem bisherigen Client lassen sich nicht laden. Beide Clients lassen sich
  nebeneinander nutzen.
</p>

**Systemvoraussetzungen:** Windows 10 oder Windows 11, eine aktuelle Linux-Distribution
beziehungsweise macOS ab 13 (Apple Silicon) oder ab 11 (Intel). Eine Installation ist nicht
nötig, .NET 8 ist enthalten.

Die Spielregeln stehen im [Handbuch](https://conspiratio.net/Conspiratio.Wiki/).

## Der bisherige Client (WinForms)

{%- assign aktuell = site.data.downloads | first %}

<p><a class="knopf" href="{{ aktuell.msi }}">Version {{ aktuell.version }} herunterladen</a></p>

<p>
  {{ aktuell.datum | date: "%d.%m.%Y" }} · {{ aktuell.groesse }} ·
  <a href="{{ aktuell.changelog }}">Changelog</a>
</p>

**Systemvoraussetzungen:** Windows 7 bis Windows 11,
[.NET Framework 4.6.2](https://dotnet.microsoft.com/download/dotnet-framework/net462),
Administratorrechte für die Installation.

### Installation

1. Auf den Downloadknopf klicken.
2. Die heruntergeladene MSI-Datei ausführen.
3. Den Installationsanweisungen folgen.

### Ältere Fassungen

<ul>
{%- for eintrag in site.data.downloads offset: 1 %}
  <li>
    Version {{ eintrag.version }} ({{ eintrag.datum | date: "%d.%m.%Y" }}, {{ eintrag.groesse }}) —
    {% if eintrag.msi %}<a href="{{ eintrag.msi }}">MSI</a> · {% endif %}
    <a href="{{ eintrag.changelog }}">Changelog</a>
  </li>
{%- endfor %}
</ul>

## Hinweise zum Spiel

Nähere Informationen stehen im [Wiki](https://github.com/Conspiratio/Conspiratio.Wiki/wiki),
im [Forum](https://forum.conspiratio.net/) oder im beigelegten ReadMe.
