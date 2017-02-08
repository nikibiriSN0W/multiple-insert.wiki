var gr = new GlideRecord('incident');
gr.initialize();
gr.short_description = 'Printer is broken again';
gr.description = 'There is something wrong with the printer again, should we get a new one?';
gr.insert();

var gs = new GlideRecord('u_incident_mitratex');
gs.initialize();
gs.short_description = gr.short_description 
gs.description = gr.description
gs.insert();
