# Day-to-Day-errors-
saving my day to day errors i'm encountering using mac terminal, notebooks, python, react native etc anything!

---

## Conda fails with

`No module named 'tqdm'`
or
`Error while loading conda entry point`

### Symptom

* `conda install` fails
* `conda config` fails
* `CONDA_NO_PLUGINS=true` does not help
* Base Python is 3.12

---

## **One-shot recovery sequence**

### 1. Repair base Python manually

Always start here.

```bash
/Users/$(whoami)/anaconda3/bin/python -m ensurepip --upgrade
/Users/$(whoami)/anaconda3/bin/python -m pip install --upgrade pip
/Users/$(whoami)/anaconda3/bin/python -m pip install tqdm
```

---

### 2. Verify fix

```bash
/Users/$(whoami)/anaconda3/bin/python - <<EOF
import tqdm
print("tqdm OK")
EOF
```

---

### 3. Restart terminal

Mandatory.

---

### 4. Repair conda properly

Once conda starts:

```bash
conda install -n base conda libmamba conda-libmamba-solver tqdm -y
```

---

### 5. Prevent recurrence

Switch solver.

```bash
conda config --set solver classic
```

Verify:

```bash
conda config --show solver
```

---

## **If conda still fails after Step 1**

Only then do a clean reinstall.

```bash
mv ~/anaconda3 ~/anaconda3_broken
```

Reinstall Anaconda fresh.

---

## Why this happens

* Conda imports `tqdm` at startup
* Python 3.12 base is fragile during updates
* Interrupted updates or mixed pip installs break core deps
* Conda cannot self-heal when its own imports fail

---

## Golden rules going forward

* Avoid `pip install` in base except emergencies
* Do not interrupt `conda update`
* Prefer solver `classic` on macOS
* Create envs for real work, keep base minimal
