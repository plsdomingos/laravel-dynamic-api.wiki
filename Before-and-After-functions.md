```php

            $this->executeBeforeFunctions();
            $this->returnObject = $this->doExecute();
            $this->executeAfterFunctions();
```

```php
    /** Execute before functions.
     * 
     * @param string $type The request type.
     * @param Request $request Request object.
     * @param string|object $model Model or model class. Model class is sent in store function.
     * @param array $data Data to be sent to the function.
     * @param string $relationModel The relation model name.
     * 
     * @return Object The model to be used in the function. Index
     * 
     */
    protected function executeBeforeFunctions(
        string $type = null,
        Request $request = null,
        array $data = null,
        string $modelClass = null,
        string $modelName = null,
        object $model = null,
        string | null $relationClass = null,
        string | null $relationName = null,
        object | null $relationModel = null,
        string $locale = null,
    ): void {
        $this->beforeFunction();

        // set values
        $type = $type ?? $this->type;
        $request = $request ?? $this->request;
        $data = empty($data) ? $this->data : $data;
        $modelClass = $modelClass ?? $this->modelClass;
        $modelName = $modelName ?? $this->modelName;
        $model = $model ?? $this->model;
        $relationClass = $relationClass ?? $this->relationClass;
        $relationName = $relationName ?? $this->relationName;
        $relationModel = $relationModel ?? $this->relationModel;
        $locale = $locale ?? $this->locale;

        $modelClass::beforeFunction(
            $type,
            $request,
            $data,
            $modelClass,
            $modelName,
            $model,
            $relationClass,
            $relationName,
            $relationModel,
            $locale,
            $this->authUser
        );
        if ($relationName !== null && $relationClass !== null) {
            $relationClass::beforeFunction(
                $type,
                $request,
                $data,
                $modelClass,
                $modelName,
                $model,
                $relationClass,
                $relationName,
                $relationModel,
                $locale,
                $this->authUser
            );
        }

        if ($this->specificModel) {
            $this->model = $model->beforeModelFunction(
                $type,
                $request,
                $data,
                $modelClass,
                $modelName,
                $model,
                $relationClass,
                $relationName,
                $relationModel,
                $locale,
                $this->authUser
            );
            if ($this->relationSpecificModel) {
                $this->relationModel = $relationModel->beforeModelFunction(
                    $type,
                    $request,
                    $data,
                    $modelClass,
                    $modelName,
                    $model,
                    $relationClass,
                    $relationName,
                    $relationModel,
                    $locale,
                    $this->authUser
                );
            }
        }
    }

    // TODO: This is a void?
    /** Execute after functions.
     * 
     * @param string $type The request type.
     * @param Request $request Request object.
     * @param string|object $model Model or model class. Model class is sent in store function.
     * @param array $data Data to be sent to the function.
     * @param string $relationModel The relation model name.
     * 
     * @return mixed The output to return.
     */
    protected function executeAfterFunctions(
        string $type = null,
        Request $request = null,
        array $data = null,
        string $modelClass = null,
        string $modelName = null,
        object $model = null,
        string | null $relationClass = null,
        string | null $relationName = null,
        object | null $relationModel = null,
        string $locale = null,
    ): void {
        // set values
        $type = $type ?? $this->type;
        $request = $request ?? $this->request;
        $data = $data ?? $this->data;
        $modelClass = $modelClass ?? $this->modelClass;
        $modelName = $modelName ?? $this->modelName;
        $model = $this->model ??
            $type === 'modelFunction' ? $this->model : $this->returnObject; // The model must the return object.
        $cloneReturnObject = $this->returnObject;
        $relationClass = $relationClass ?? $this->relationClass;
        $relationName = $relationName ?? $this->relationName;
        $relationModel = $relationModel ?? $this->relationModel;
        $locale = $locale ?? $this->locale;

        $this->returnObject = $modelClass::afterFunction(
            $type,
            $request,
            $data,
            $this->returnObject,
            $modelClass,
            $modelName,
            $model,
            $relationClass,
            $relationName,
            $relationModel,
            $locale,
            $this->authUser
        );
        if ($relationName !== null && $relationClass !== null) {
            $this->returnObject = $relationClass::afterFunction(
                $type,
                $request,
                $data,
                $this->returnObject,
                $modelClass,
                $modelName,
                $model,
                $relationClass,
                $relationName,
                $relationModel,
                $locale,
                $this->authUser
            );
        }

        if (!$this->relationBulk) {
            if ($this->specificModel) {
                if ($this->relationSpecificModel) {
                    $this->returnObject = $relationModel->afterModelFunction(
                        $type,
                        $request,
                        $data,
                        $modelClass,
                        $modelName,
                        $model,
                        $relationClass,
                        $relationName,
                        $relationModel,
                        $locale,
                        $this->authUser
                    );
                    // Model Function must return the function result and not the after function.
                    $this->returnObject = $type !== 'modelFunction' ? $this->returnObject : $cloneReturnObject; // The model must the return object.
                    return;
                }
                $this->returnObject = $model->afterModelFunction(
                    $type,
                    $request,
                    $data,
                    $modelClass,
                    $modelName,
                    $model,
                    $relationClass,
                    $relationName,
                    $relationModel,
                    $locale,
                    $this->authUser
                );
                // Model Function must return the function result and not the after function.
                $this->returnObject = $type !== 'modelFunction' ? $this->returnObject : $cloneReturnObject; // The model must the return object.
                return;
            }
        }
        $this->afterFunction();

        // Model Function must return the function result and not the after function.
        $this->returnObject = $type !== 'modelFunction' ? $this->returnObject : $cloneReturnObject; // The model must the return object.
    }

```