Most information from - [Connect Streamlit to Google Cloud Storage](https://docs.streamlit.io/develop/tutorials/databases/gcs)

# Create a service role for viewing data
<img width="1483" alt="image" src="https://github.com/user-attachments/assets/1a8e3d70-109c-48d3-a0b7-35d06cfda1e3" />
<img width="872" alt="image" src="https://github.com/user-attachments/assets/dad21a54-c24b-43e4-8122-3cd00d91b756" />
<img width="551" alt="image" src="https://github.com/user-attachments/assets/e78290b0-8718-46ff-90d2-eb4cd6370689" />
<img width="827" alt="image" src="https://github.com/user-attachments/assets/4e5bd121-89a9-42ca-8b1b-46f841f18aec" />

# Modify the code
- Save the json file in a toml file and format instead. Will use it later.
- `pip install st_files_connection`
- In the code
  ```python
  from st_files_connection import FilesConnection
  ```

  > Use conn.fs to access the [underlying FileSystem object API](https://filesystem-spec.readthedocs.io/en/latest/api.html#fsspec.spec.AbstractFileSystem).
(https://github.com/streamlit/files-connection)

  ```python
  conn = st.connection("gcs", type=FilesConnection)
  fs = conn.fs  # Get the underlying fsspec filesystem
  covid_files = fs.glob(f'gs://{BUCKET_NAME}/final_project/data/processed_data/covid_*_all.csv')
  covid_files_US = fs.glob(f'gs://{BUCKET_NAME}/final_project/data/processed_data/covid_*_US.csv')
  flight_files = fs.glob(f'gs://{BUCKET_NAME}/final_project/data/processed_data/flight_*_US.csv')

  df_covid_month = pd.concat([pd.read_csv(fs.open(file)) for file in covid_files], ignore_index=True)
  ```

  Refer to the code for examples:
  https://github.com/YC-1412/CISC525_final_project/blob/25612ce9b979c7938cf40ac21f32cde942848823/deployment/src/streamlit_app_V2_1.py#L20-L48

# Deploy

<img width="1478" alt="image" src="https://github.com/user-attachments/assets/5b52e290-3bab-4e0d-8b31-1257044c6a88" />

<img width="1083" alt="image" src="https://github.com/user-attachments/assets/9a920863-9293-47b0-97ad-1cf23fe5a6b2" />

<img width="834" alt="image" src="https://github.com/user-attachments/assets/e7bc9a59-883a-4648-b33b-22917689d834" />

- Paste the URL to the streamlit.py file

  <img width="831" alt="image" src="https://github.com/user-attachments/assets/4313f0a6-8e42-4312-9eda-921f954554b0" />

- Copy the info from toml file here. Any environment variables are saved there as well as below.

  <img width="760" alt="image" src="https://github.com/user-attachments/assets/a5a35ab7-d24f-44a8-a758-3ddb2c649c51" />

- Done!




