# AI-Chat Saver — Privacy policy

Last updated: 21 October 2026.


What Data Is Processed

The extension saves the AI conversations selected by the user: titles, page URLs, messages, links, and available images. The library also contains the login credentials for connected accounts, source projects, folders, instructions, tags, bookmarks, summaries, and settings.

Conversation content may include personal and other sensitive information that the user has posted in the conversations themselves.


Connections and Data Collection

A single open conversation can be saved manually. Automatic data collection begins once the user connects to the relevant AI service and enables library saving. The user’s existing login credentials for the website are used.

Access to websites is requested when features are enabled. To save images from third-party URLs, a separate general access permission for all websites is required. This permission does not include the collection of browsing history from third-party websites.

At the user’s discretion, the titles and links of open Google Docs and Sheets are added to the catalog. Their content is not read.


Storage and Sharing

The working library is stored locally in the Chrome profile. Users can save individual conversations, the entire library, and the summary catalog as files, or copy the text to the clipboard.

If the user opts in to Google, the entire library can be saved to the user’s Google Drive. The consolidated Google Sheet contains titles, links, information about how conversations are organized, summaries, results, and keywords. The full text of messages is not uploaded to the consolidated sheet.

Google’s access is limited to files created or authorized for the app within the `drive.file` scope. Authentication is handled by Chrome; Google tokens are not written to the exported library.

When local processing is enabled, conversation texts are transmitted to the Ollama program on the same computer via the address 127.0.0.1. The extension does not send them to an external model provider.

The developer does not receive the contents of the library. The extension does not use the developer’s server, advertising, analytics, or data sales. The data is not used for advertising profiling, credit scoring, or training the developer’s models.


Requests to Third-Party Sites

When collecting conversations, the extension accesses connected AI services. To download images, it may access the sites where they are hosted using the user’s current login credentials. These sites receive the standard information included in a network request. 

Saved pages may contain external links. Opening links or external resources triggers requests to the corresponding websites. Google and other services are also subject to their own privacy policies.


Management and Deletion

Users can disable services, images, cloud storage, and local processing. Disabling these features does not delete previously saved data.

Data is stored until the user deletes it. Uninstalling the extension deletes its local Chrome database but does not delete downloaded files or data stored in Google Drive. The user must delete these separately. Google permissions can be revoked in the security settings of your Google Account.

Copied text is subject to the operating system’s clipboard settings, including history and synchronization, if enabled.


Changes and Contact

This policy is updated whenever data processing practices change.

Privacy questions: deutcode@gmail.com.
