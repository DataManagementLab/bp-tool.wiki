## Structure of the Code Base

### Entry point

The entry point for the BP Tool is the `bptool` subdirectory. Here are the settings defined and the most top-level URLs.\
This part of the system also includes the LTI login interface which handles the login via Moodle.

### Business Logic

The Business Logic is found in the `bp` subdirectory. It is divided into several systems.\
The core part of the system represents the smallest usable part of the BP Tool on which everything else can depend.
It's currently contained in the top-level files with its models, views, forms and URLs.\
The other six systems are `tllogs`, `timetracking`, `grading`, `orgalogs`, `index` and `dataimport`. Each of these systems is mostly self-contained and should only depend on the core. As such, they have their own URLs and models (which are imported to the top-level), and some number of views, forms and templatetags (which only depend on their and the core models).

### Templates

The templates are organised similarly to the business logic. Only exception is the project section which contains templates for the template tags regarding the dynamic rendering of the project pages.\
Basically, if there is a folder `X.Y` that contains views, then there is probably also a folder `bp/X.Y` that contains its templates.

### Tips for orientation

If you want to find some functionality based on the url of its view, it's always a good start to look at `bptool/urls.py`. Mostly like though it will be in `bp/urls.py` or its subsystems respectively.\
Let's take the grading column on the project overview list. We want to add a new grade type:
1. The first question to ask is: "To which general system does this functionality belong?" Here it's clearly the grading subsystem.
2. Once we are in `grading`, we ask "Who is the functionality intended for?" In our case it's the orga team.
3. Is the functionality complete on its own? No, the grade column is part of the project list, so we go to the `templatetags`.
4. To which greater structure does it belong? To the project overview list, so we select that tags file.
5. Now we can add our new parameters to the context. Conveniently, the template path is there too.

These steps could have been used to find the template directly too for some purely visual changes. 

## Dynamic rendering using template tags
### Structure
The project views are particularly interesting as they are almost entirely created dynamically. In general, each system registers its contribution to the dynamic structure as a tag. That registered tag is then passed on to the top-level tag which renders all registered tags.

To that end, the registration management of each dynamically created structure is in its own tags file in `bp/templatetags`. It defines the tags that must be provided and which parameters those tags have available to them. Using that specification, two objects are generated:
1. The first one is used for registering the tags. Once all tags are provided, they are automatically added to the registered tags.
2. The second one is used by the top-level tag to query all registered tags as a list.
Very much important is also the priority that is given to each set of tags, as that determines in which order they will be returned to the view. Lower usually means first.

This decoupling makes it possible to move the logic of the partial views into their respective subsystem (like the grading column being computed in the grading subsystem) whilst showing them all on one page. They may also be added and removed at any time (restart is necessary though).

### Adding new dynamic structure
The dynamic structure as a whole is registered as a tag in `bp/templatetags/tags_bp.py`. It needs a registration manager in order to query the registered tags, which is defined via a spec (Enum with parameters as values). The managers are created and can be used by the various subsystems to register tags.

Next are the templates. The tag of the whole structure is an inclusion tag, i.e. in can be used by just writing its name in the tag. The tag will be replaced by the HTML of the structure.\
In the template of the structure, each registered tag will be rendered separately. To achieve that, the `render` tag must be used (import from `tags_bp`) with first the string name of the tag and then the tag set to which it belongs (usually the one where the managers were created above). Lastly, the template for each individual tag must be created with the context provided by the spec.