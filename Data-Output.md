
<img width="660" height="450" alt="ThankYou" src="https://github.com/user-attachments/assets/92b296d7-a78c-4d2a-b96a-4725f617964d" />


<img width="660" height="450" alt="SessionEnd" src="https://github.com/user-attachments/assets/556e06b4-4d47-4fc0-8014-df4f31b31472" />


Each session writes three files in `data/`:

```text
<participant>_S<session>_<timestamp>_raw.csv
<participant>_S<session>_<timestamp>_continuous.csv
<participant>_S<session>_<timestamp>_config.json
```

## CSV files

- `raw.csv` contains every successful gamepad poll.
- `continuous.csv` contains readings sampled at the configured output rate.
- Both files include continuous and summary rows when those modes are enabled.

Important fields include:

- `trial`, `stimulus_id`, and `stimulus_kind`
- `phase` (`trace` or `summary`)
- Raw, mapped, valence, and arousal values
- Button states
- Requested and achieved sampling rates
- Rating scale, mapping, labels, and display settings

Raw values are retained so later analysis can repeat mapping and scaling.

## Configuration JSON

The JSON file records the complete session configuration, including participant
details, stimuli, protocol, display settings, input settings, and runtime
facts such as monitor refresh rate.
