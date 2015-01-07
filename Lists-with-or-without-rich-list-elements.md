To create a list featuring lines with a leading picture, for example, use this:  

CSS:

	ul[role="list"] { 
		padding: 0;
	}

	ul[role="list"] > li {
		padding: 10px 15px;
	}

	ul[role="list"] > li.rich {
		display: table;
		width: 100%;
		padding: 0;
	}

	ul[role="list"] > li.rich > div {
		display: table-cell;
	}

	ul[role="list"] > li.rich > .media {
		width: 50px;
		height: 100%;
		background: #4679BD;
	}

	ul[role="list"] > li.rich > .text {
		vertical-align: middle;
		padding: 10px;
	}


HTML:  
        <ul role="list" data-type="stack-vertical">
            <li class="rich">
                <div class="media"></div>
                <div class="text">Erstens</div>
            </li>
            <li>Zweitens</li>
            <li>Drittens</li>
            <li>Viertens</li>
            <li>Fünftens</li>
        </ul>
