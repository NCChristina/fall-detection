# Fall Detection (Portfolio-Ready)

Clean, reproducible repo for an end-to-end fall detection project.
This mirrors real-world ML repos (scripts, configs, README, no raw data in git).

## Quickstart
1) pip install -r requirements.txt
2) python src/data_prep.py --config config/data.yaml
3) python src/train.py --config config/train.yaml
4) python src/evaluate.py --runs_dir ../yolov5/runs/val/exp
5) streamlit run app/streamlit_app.py
