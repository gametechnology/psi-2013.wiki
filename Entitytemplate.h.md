<pre>
#ifndef ENTITY_TEMPLATE_H
#define ENTITY_TEMPLATE_H

#include "Engine/Entity.h"
#include "Engine/Game.h"

class EntityTemplate : public Entity{

public:
	EntityTemplate();
	~EntityTemplate();

	virtual void onAdd();
	virtual void init();
	virtual void update();
	virtual void destroy();
	virtual void handleMessage(unsigned int message);
	virtual void lateUpdate();
	virtual void draw();
};


#endif
</pre>