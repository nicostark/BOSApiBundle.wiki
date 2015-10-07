# How to create the API Documentation

First of all, open the Controller you wish to add an API Documentation to.
Now, we're going to add the ApiBundle namespaces:

    use BOS\ApiBundle\Annotations\BOSApiController;
    use BOS\ApiBundle\Annotations\BOSApiMethod;

Also, for this sample we'll use:

    use Symfony\Component\HttpFoundation\Response;

**BEFORE YOU START**: ALWAYS remember to cache:clear your project after you modify any routes or add any annotations. Otherwise it won't work right.

Now, let's configure the title, description, and some data about our API:

	/**
	 * 
	 * @author nbullorini
	 * @BOSApiController(
	 * 		title="Awesome API!",
	 * 		description="This is my awesome API, use it now!",
	 *  	version="1.0",
	 *  	base="http://mydomain.com/apibundle",
	 *  	http_headers_title = "HTTP Headers",
	 *  	http_headers_description = "Use the token we sent you by email.",
	 *  	http_headers = {
	 *  		{"header": "Authorization", "description": "your_access_token"}
	 *  	}
	 *  )
	 *
	 */

	class MyController extends Controller{

        /**
		 * @Route("/", name="my_api_index")
		 */
		public function indexAction(Request $request)
		{
			return new Response("");
		}

	}


***
Note that by setting those annotations on your controller, you're setting that controller's url as the api doc URL. For example, if your controller is under /my/test then the generated api documentation will be shown in /my/test. <br/><br/>
<b>You need an index action on your controller for this to work.</b><br/>
***
**Lets describe this parameters a little bit:**<br/><br/>
**title**: This is the name you want to give to your api.<br/>
**description**: Some description to let your users know what your api is about.<br/>
**version**: The version you want to give to your api.<br/>
**base**: The base url of the api.<br/><br/>

Now, as you know, some Web Services require extra http headers to authenticate a user.
If this is your case, you'll be interested in this parameters, otherwise you won't:<br/><br/>

**http_headers_title**: The title of the panel that explains to the user which HTTP Headers are required to work. Normally you'll want this to be 'HTTP Headers'. <br/>
**http_headers_description**: Some description explaining why you need the extra http headers. <br/>
**http_headers**: A JSON array of the needed HTTP Headers. Each one has two attributes, name and description. <br/>

***

Now that we've configured the API general information, we'll add an empty restful method to test it out:

    /**
     * @param Request $request
     * @Route("/actions/cool", name="_my_cool_action")
     * @Method({"POST"})
     * @BOSApiMethod(
     * 		title="This is a cool method of my API",
     * 		description="This method will allow you to see how cool i am",
     * 		parameters={
     * 			{"name": "param1", "description": "My first param", "mandatory": false},
	* 			{"name": "param2", "description": "My second param", "mandatory": true} 
     * 		}
     * )
     */
    public function myCoolAction(Request $request){
    	
    }

Parameters on this one were pretty straightforward right? :+1: 

***
That's it! You can now start developing your API.