<pre>
#include "EntityTemplate.h"


EntityTemplate::EntityTemplate(){
	/**
	Put your code here
	*/
}

void EntityTemplate::onAdd(){

	/**
	Put your code here
	*/

	Entity::onAdd();
}

void EntityTemplate::init(){

	/**
	Put your code here
	*/

	Entity::init();
}

void EntityTemplate::destroy(){

	/**
	Put your code here
	*/

	Entity::destroy();
}

void EntityTemplate::update(){

	/**
	Put your code here
	*/

	Entity::update();
}

void EntityTemplate::lateUpdate(){

	/**
	Put your code here
	*/

	Entity::lateUpdate();
}

void EntityTemplate::draw(){

	/**
	Put your code here
	*/

	Entity::draw();
}

void EntityTemplate::handleMessage(unsigned int message){
	
	/**
	Put your code here
	*/

	Entity::handleMessage(message);
}

EntityTemplate::~EntityTemplate(){
	
	/**
	Put your code here
	*/

	Entity::~Entity();
}
</pre>