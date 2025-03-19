
# Plan

**Objective** - To create and publish an MVP product of OGV

**Overall Idea** - This year we are planning to take a different approach. In the past years, we noticed a trend of re-writing the project again just because the technology was not viable or streamed line anymore. That is a huge problem since all the hard work done by the past contributors goes to waste, not wholly, but still, there's a lot that can be done other than rewriting the whole project. 

**Solution** - To end this cycle, we came up with an idea that is simply breaking down the project into modules or libraries (Which will be publically available). Now on the most basic level, a project may consist of the following things➖

- **Coding Language** - Javascript In our case (I won't write Programming cause I hate calling Javascript a programming language so using generic terms)
- **Frontend Code** (Tend to change)
- **Backend Code** (Tend to change)
- **Business Logic** (This stays the same)
    - Conversions
    - The 3D Viewer
    - Uploading a Model

## Directions

### Conversion Service (WIP) - 
As the name suggests, this will offer a conversion service that will leverage the brl-cad gcv conversion library

#### **1. Core Requirements**

**File Upload & Conversion**
-   Users can drag and drop or select files for upload.
-   Supported file formats: STL, OBJ, 3DM, etc.
-   Background processing using BRL-CAD’s `gcv` library.
-   Automatic conversion to polygonal formats for web display using the 3d viewer.

**User File Retention & Management & History**

-   Users can access a history of their previously uploaded and converted files.
-   Ability to **download, rename, or delete** converted files.
-   Define **file retention policies** (e.g., files expire after X days, 7 days seems good).

**Download Options**

-   Provide different file format download options post-conversion.
-   Option to zip multiple converted files for bulk download.

**Conversion Progress & Notifications**

-   Show real-time conversion progress with a progress bar.
-   Notify users via **in-app** when conversion is complete (for larger files).

**Multi-File Upload & Batch Conversion**

-   Allow users to upload multiple files at once.
-   Convert files in parallel if possible otherwise, the queue is fine for the first build.

**Sharing & Access Control**

-   Generate **shareable links** for converted files.
-   Option to set expiration dates for shared links.
-   Ability to control access (public/private links).

### **2. User Interface & Experience (UI/UX) Requirements**

**Simple & Intuitive UI**

-   Minimalist design with drag-and-drop file upload.
-   Clear status indicators (e.g., “Uploading...”, “Converting...”, “Completed”).
-   Show file preview before and after conversion.

**Dashboard for Users**

-   Users can view and manage their uploaded/conversion history.
-   Filter/sort/search converted files by format, date, or filename.
-   Keeping a limit to the history would be better since storage would cost money. Like a file lives for 7 days max.

**Mobile-Friendly UI**

-   Ensure the UI is responsive for mobile and desktop users.

----------

### **3. Security & Compliance Requirements**

**User Authentication & Access Control**

-   Option to sign in via email, Google, or GitHub.
-   Only authenticated users can retain files beyond a session otherwise the files would be removed immediately.

**File Security & Compliance**

-   Ensure **secure file storage** (encryption, controlled access).
-   STIG, OWASP, or Dependency-Check compliance for security audits.

**Rate Limiting & Abuse Prevention**

-   This is not the first feature we want to implement but this would be important to avoid attacks and exploitation of the platform.

----------

### **4. Infrastructure & Performance Requirements**

**Scalability**

-   Ability to handle **multiple conversions in parallel**.
-   Queueing system for large files (e.g., use Redis queues).

**Storage & Retention Policies**

-   Define file retention policies (e.g., auto-delete after X days).
-   Use **cloud storage (AWS S3, Azure Blob, or self-hosted)**.

**Logging & Monitoring**

-   Track conversion logs & errors for debugging.
-   Monitor server load and optimize processing times.

----------

### **5. Future Scope**

**API for Developers (Not a Priority)**

-   Offer a REST API for external integrations.
-   Allow bulk uploads and webhook notifications.

**User Preferences**

-   Option to receive email updates on conversion status.


2. Model Repository (WIP) - 

Common Objectives -

1. Making OGV use [**[gcv](https://github.com/BRL-CAD/brlcad/tree/main/src/libgcv)**](https://github.com/BRL-CAD/brlcad/tree/main/src/libgcv) to load more than just .g files (e.g., also upload stl, obj, and 3dm)
2. Convert them automatically behind the scenes to polygonal for web display.
3. target some specific use case like as a model repository (i.e., for downloads like grabcad) or as a conversion service (i.e., upload and be given download options)

Compliance Requirements -

- fully audit the code for STIG compliance (a series of about 200+ checks on the source code)
- OR
- owasp
- OR
- dependency-check.

# Design and Wireframe

…

WIP