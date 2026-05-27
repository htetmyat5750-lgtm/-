# -import os
import time
from threading import Thread

def auto_delete():
    while True:
        folder = "downloads"

        for file in os.listdir(folder):
            path = os.path.join(folder, file)

            if os.path.isfile(path):
                os.remove(path)

        time.sleep(3600)

Thread(target=auto_delete).start()
