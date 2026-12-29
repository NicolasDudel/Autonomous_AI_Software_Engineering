# Paper: Autonomous AI Software Engineering

LaTeX-Fassung des Seminarpapers im LNI-Format. Jedes Kapitel hat eine eigene Datei in `kapitel/`.

## So schreibt ihr

1. In GitHub Desktop **Fetch origin** und dann **Pull origin** anklicken, damit ihr den neuesten Stand habt.
2. Nur die eigene Kapiteldatei bearbeiten. So überschreibt ihr euch nicht gegenseitig.
3. Erledigte graue Notizen löschen, also alles von `\begin{notiz}` bis `\end{notiz}`.
4. Kurze Nachricht eintragen, **Commit to main**, dann **Push origin**.

## So seht ihr das PDF

- **Ohne Installation:** GitHub baut das PDF nach jedem Push neu. Ihr findet es unter **Actions** > **Paper als PDF** > neuester Lauf > **Artifacts** > **paper**. Ein rotes Kreuz heißt, dass im LaTeX-Code ein Fehler steckt.
- **Auf dem eigenen Rechner:** aktuelles TeX Live oder MiKTeX installieren und `paper.tex` übersetzen. Reihenfolge: `pdflatex`, `biber`, zweimal `pdflatex`.

## Die wichtigsten Befehle

| Ziel | LaTeX |
| --- | --- |
| Unterkapitel | `\subsection{Titel}`, tiefer geht es im LNI-Format nicht |
| Quelle zitieren | `\cite{peffers2007dsr}` |
| Auf Abbildung, Tabelle oder Kapitel verweisen | `\cref{fig:prozess}`, am Satzanfang `\Cref{fig:prozess}` |
| Anführungszeichen | `\enquote{Text}` |
| Aufzählung | `\begin{itemize}`, je Punkt `\item Text`, `\end{itemize}` |
| Sonderzeichen | `\%`, `\&`, `\_`, `\#` |

Neue Quellen kommen in `literatur.bib`. Am einfachsten kopiert ihr dort einen ähnlichen Eintrag und ändert ihn.

## Vor der Abgabe

- [ ] Namen in `paper.tex` eingetragen
- [ ] Alle Notizen gelöscht
- [ ] Abstract passt zu den Ergebnissen und hat 70 bis 150 Wörter
- [ ] 12 bis 15 Seiten Inhalt ohne Abbildungen
- [ ] Alle Quellen selbst geöffnet, Abrufdatum in `literatur.bib` angepasst, Preprints gekennzeichnet
- [ ] Deckblatt und Eigenständigkeitserklärung als PDF ergänzt

**Wichtig:** Dieses Repository ist öffentlich. Matrikelnummern und Unterschriften gehören nicht hinein.
