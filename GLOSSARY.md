# Glossary

## Nachtfenster

Der Zeitraum, in dem der Nachtmodus gilt. Es beginnt mit dem Start des
Nacht-Schedules und endet mit dem Zeitpunkt des Morgen-Plans.

## Nacht-Preset

Das Preset, das während des Nachtfensters auf den Thermostaten gilt
(standardmäßig `sleep`). Es ist pro Automation fest und nicht Teil des
Morgen-Plans.

## Morgen-Plan

Die Kombination aus Morgen-Preset und Morgen-Zeit, die nach dem Nachtfenster
angewendet wird. Er ist auf dem Dashboard sichtbar und dort änderbar.

## Morgen-Preset

Der Preset-Teil des Morgen-Plans. Er wird beim Nachtstart standardmäßig aus dem
Preset abgeleitet, das vor der Nacht auf den Thermostaten aktiv war.

## Morgen-Zeit

Der Zeit-Teil des Morgen-Plans. Sie beendet das Nachtfenster und ist
standardmäßig das Ende des Nacht-Schedules.

## Away-Guard

Die Regel, dass Thermostate im Preset `away` während des Nachtfensters nicht auf
das Nacht-Preset geschaltet werden.

## Override

Ein bestätigter Morgen-Plan, der beim nächsten Nachtstart nicht durch den
abgeleiteten Standard ersetzt wird. Beim Nachtende wird er auf alle geeigneten
Thermostate angewendet (auch `away`) und danach verbraucht.

## Manueller Eingriff

Eine Preset-Änderung an einem Thermostat, die nicht vom Nachtmodus stammt. Sie
beendet die Nachtkontrolle für dieses Thermostat bis zum Morgen.
