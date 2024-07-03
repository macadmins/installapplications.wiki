FileWave has a [knowledgebase article](https://kb.filewave.com/books/apple-school-business-manager/page/dep-notify-how-to-provide-progress-visibility-during-dep-activation-macos) describing how to use InstallApplications and DEPNotify to take the place of their own FileWave client package.

The article does make certain assumptions; namely:
1. You'll be using DEPNotify along with InstallApplications
2. You'll be hosting the InstallApplications json and payload files (packages and/or scripts) on the FileWave server itself, using its embedded instance of Apache.

If both of those assumptions hold, you can follow the article as-written.

If you're not using DEPNotify, then naturally you can skip anything having to do with that.

If you're not using the FileWave server to host your json and payload files, then you can skip the section named "Hosting and Serving your packages via the FileWave Server" and also note that any URLs that point to <your_filewave_server> in the article should point to whatever server is actually hosting that content.