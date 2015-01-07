To build a base module, the following CSS and HTML is used:

CSS:  

	.module {
	    margin: 5px;
	    border: 1px solid rgba(0, 0, 0, 0.2);
	    border-radius: 4px;
	    box-shadow: 0 1px 5px rgba(0, 0, 0, 0.2);
	}
	
	.module > header,
	.module > footer,
	.module > div[role="content"]:not(.module) {
	    padding: 15px;
	}
	
	.module > header {
	    border-bottom: 1px solid rgba(0, 0, 0, 0.15);
	}
	
	.module > footer {
	    border-top: 1px solid rgba(0, 0, 0, 0.15);
	}
	
	
	.module > div[role="content"]:not(:only-child):not(:last-of-type) {
	    border-bottom: 1px solid rgba(0, 0, 0, 0.15);
	}
	

HTML:  

	<div class="module" role="content">
	    <header>
	         <h1>Header Text</h1>
	    </header>
	    <div role="content">Lorem.</div>
	    <footer>
	         <h1>Footer Text</h1>
	    </footer>
	</div>


This results in a basic, nestable multi-purpose module you can use as a container for other components.