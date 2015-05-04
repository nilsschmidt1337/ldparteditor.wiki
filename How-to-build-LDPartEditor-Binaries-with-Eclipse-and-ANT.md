## Preconditions:

LDPartEditor depends on a whole bunch of libraries. The initial setup is not easy.

### SWT
- You'll need the Standard Widget Toolkit (SWT) [Version 4.332]

And the addtional JAR's (they are included in the source)
- swt-grouplayout.jar
- swing2swt.jar

### jFace
You'll need the following JAR's
- org.eclipse.core.commands_3.6.0
- org.eclipse.equinox.common_3.6.0
- org.eclipse.jface.source_3.5.0
- org.eclipse.jface_3.5.0
- org.eclipse.osgi_3.6.0
- org.eclipse.ui.workbench_3.1.0

### Eclipse Plugins
You'll need the following JAR's, too
- org.eclipse.core.databinding_1.4.1.v20130515-1857.jar
- org.eclipse.core.databinding.beans_1.2.200.v20130515-1857.jar
- org.eclipse.core.databinding.observable_1.4.1.v20130515-1857.jar
- org.eclipse.core.databinding.property_1.4.200.v20130515-1857.jar
- org.eclipse.jface.databinding_1.6.200.v20130515-1857.jar
- com.ibm.icu_50.1.1.v201304230130.jar

### com.sun.tools (optional)
- tools.jar (to compile java sourcecode at runtime)