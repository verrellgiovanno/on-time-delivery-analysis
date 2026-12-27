# On-time delivery analysis

> Note: Kirim Cepat is a fictional company and the data is synthetic.

Kirim Cepat is a last-mile delivery startup. Over the last quarter, the on-time delivery rate dropped in one operating city, but it is not yet clear whether this is a real shift or normal weekly noise. Management wants a defensible read before acting (switching courier partners, adding fleet, etc.).

## Result

The drop is real. In Surabaya, the on-time rate fell by 17.4 percentage points (95% CI 15.1 to 19.7). It comes from one courier, Antar Jaya, whose on-time rate there fell by 41.5 points (95% CI 38.0 to 45.0) from week 8.

The recommendation is to warn Antar Jaya and ask for the cause and a fix, then move its Surabaya orders to the other couriers if it does not recover within 2 weeks.

## Files

| File | Content |
|---|---|
| `on_time_delivery_analysis.ipynb` | Data validation, cleaning, analysis and recommendation |
| `docs/decision_brief.md` | Decision owner, target metric, cost of error, definitions and decision rule |
| `data_dictionary.md` | Description of each column |
| `kirim_cepat_delivery_events.csv` | Raw data: 27,387 rows, synthetic |

## How to run

**Google Colab**

1. [Open the notebook in Colab](https://colab.research.google.com/github/verrellgiovanno/on-time-delivery-analysis/blob/main/on_time_delivery_analysis.ipynb).
2. Download `kirim_cepat_delivery_events.csv` from this repository and upload it to the session (folder icon on the left).
3. Choose Runtime > Restart session and run all.

**On your computer**

```
git clone https://github.com/verrellgiovanno/on-time-delivery-analysis.git
cd on-time-delivery-analysis
pip install pandas numpy scipy matplotlib notebook
jupyter notebook on_time_delivery_analysis.ipynb
```

The CSV path is set by `CSV_PATH` in the first code cell. Change it if the file is somewhere else.
