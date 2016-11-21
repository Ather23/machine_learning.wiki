Welcome to the machine_learning wiki!

To run this as a service please edit the following file paths:

if __name__ == "__main__":
    sp_ctx = init_spark_context()
    sys.path.append('/kmeans')
    config = get_kmeas_config()
    MODEL_PATH = config["model_path"]
    create_app(sp_ctx, MODEL_PATH)