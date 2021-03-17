## Check your YAML

Before creating your PR. Please check your YAML is correctly formed. The best way to do this is to use the [YAML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) in VS Code or Azure Data Studio and look for the problems. This will save you many hours of frustration with spaces ;-)

With the extension installed in Azure Data Studio and the YAML file open. Take a look in the terminal panel at the bottom. If you have it closed pressing `CTRL + '` will open it or `CTRL + SHIFT + P` and search for Terminal Focus and select Terminal: Focus on Terminal View

![image](https://user-images.githubusercontent.com/6729780/110960322-86f3b500-8346-11eb-93bb-08e0418403ad.png)

In the panel, you will see a Problems Tab

![image](https://user-images.githubusercontent.com/6729780/110960688-eb167900-8346-11eb-8c82-fbc9fb2ae2e8.png)

If it looks like this and you have the YAML file open then the YAML is formatted correctly.

However, if there are issues you will see a number next to the Problems tab

![image](https://user-images.githubusercontent.com/6729780/110960858-1a2cea80-8347-11eb-88fd-d4caf85e3402.png)

You will also notice in the file that there are little red squiggles near the issue. In YAML files these are sometimes difficult to notice

Clicking on the Problems tab will show the "problem" and the location. Clicking on it will move the focus to the place in the file where the issue is.

![image](https://user-images.githubusercontent.com/6729780/110961245-7bed5480-8347-11eb-95b7-a04a6cc0eda0.png)

You will need to fix the file so that the problems go away. It will automatically refresh after a brief period of time. With YAML the problem is often to do with spaces. In the example above, there is an extra space before call for speakers.

Next - [Create a Pull Request to the Data Saturdays GitHub repository](How-to-add-a-New-Event)

