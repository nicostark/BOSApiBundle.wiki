# Installation & Configuration

First of all, add the bundle through composer:

`composer require buddiesofsymfony/api-bundle`

When finished, run:

`app/console assets:install` or `app/console assets:install --symlink` if you prefer.

Now the last step! Add this line to your AppKernel.php:

`new BOS\ApiBundle\BOSApiBundle()`

**That's it!** You're ready to use the bundle. Wasn't that hard was it!? <br/>
You can now move on to the [Creating the API Documentation section](https://github.com/nicostark/BOSApiBundle/wiki/Creating-the-API-Documentation)