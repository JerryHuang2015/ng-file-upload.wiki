```
/**
 * Create file upload
 */
exports.create = function (req, res, next) {
	var data = _.pick(req.body, 'type')
		, uploadPath = path.normalize(cfg.data + '/uploads')
		, file = req.files.file;

        console.log(file.name);
	console.log(uploadPath);
};

```