Todo

1. Will need to send this for processing asynchronously - possibly Redis and a worker service.

``` csharp
    [HttpPost("process")]
    public async Task<IActionResult> Process(FileUpload fileUpload)
    {
        //Process the image
        var result = await imageService.Process(
            fileUpload.ImageFile!.OpenReadStream(),
            fileUpload.ImageFile.ContentType
        );
        
        await recipeService.SaveRecipeFromResult(result);

        return Ok(result);
    }
```


