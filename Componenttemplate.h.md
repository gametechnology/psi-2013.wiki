<pre>
#ifndef COMPONENT_TEMPLATE_H
#define COMPONENT_TEMPLATE_H

#include "Engine\Component.h"

class ComponentTemplate : public Component {
public:
	ComponentTemplate();
	virtual ~ComponentTemplate();

	virtual void onAdd();
	virtual void init();
	virtual void update();
	virtual void draw();

	virtual void handleMessage(unsigned int message);
};

#endif
</pre>