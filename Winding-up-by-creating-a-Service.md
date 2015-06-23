Welcome to the Sub-Downloader wiki!

After doing as mentioned in **README.md**, you need to create a *service* that is just going to call *main_script.py*. Just follow the steps and you will be done!

 
1. Do a *Spotlight* search for *Automator*. Click on it.
2. Under *Choose a type for your document*, Click on **Service**. Click on **Choose**.
3. Make sure, just above the left-most pane **Actions** is selected, if not, then select it. Then in the search bar, search for *Shell script*. Drag and drop **Run Shell Script** in the most obvious space possible (Hint: *Drag actions or file here to build your workflow*).
4. Now choose **Service receives selected** and choose **movie files**.
5. Copy and paste the code below in the empty field in *Run Shell Script*.
    
        cd ~/Sub-Downloader
        for f in "$@"
        do
            python main_script.py "$f"
        done
6. Choose `as arguments` in the `Pass input` drop down menu in *Run Shell Script*.
7. **Save!!**. Name it anything you want. **Note: This is the name that will appear when you will be using the service**